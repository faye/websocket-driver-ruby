## 1. Title

Uncaught `WebSocket::Extensions::Parser::ParseError` in client handshake allows a malicious server to crash the client process

## 2. Summary

`WebSocket::Driver::Client` parses the `Sec-WebSocket-Extensions` header from the server's `101 Switching Protocols` response but only handles `WebSocket::Extensions::ExtensionError`. A syntactically invalid header value makes `WebSocket::Extensions::Parser.parse_header` raise `WebSocket::Extensions::Parser::ParseError`, which is not rescued and escapes `WebSocket::Driver::Client#parse`. The exception is not part of the documented API contract (protocol errors are reported through the `:error` event) and terminates the host process in common clients such as `faye-websocket` running on EventMachine.

## 3. Details

- Affected component: `lib/websocket/driver/client.rb`, `validate_handshake` (lines 131-135 in 0.9.2).
- Dependency: `websocket-extensions` 0.2.0 / 0.3.0 (`lib/websocket/extensions.rb:97-98`, `lib/websocket/extensions/parser.rb:68-74`).

`Client#validate_handshake` calls `activate` inside a rescue that only covers `ExtensionError`:

```ruby
begin
  @extensions.activate(@headers['Sec-WebSocket-Extensions'])
rescue ::WebSocket::Extensions::ExtensionError => error
  return fail_handshake(error.message)
end
```

`Extensions#activate` unconditionally calls `Parser.parse_header(header)`. `parse_header` raises `Parser::ParseError` (a subclass of `ArgumentError`, defined at `parser.rb:66`) when the header does not match the `Sec-WebSocket-Extensions` grammar. `ParseError` is not an `ExtensionError`, so it propagates out of `activate`, out of `validate_handshake`, and out of `Client#parse` to the caller's I/O loop.

Any non-empty, syntactically invalid value triggers this, for example:

- `Sec-WebSocket-Extensions: ;`
- `Sec-WebSocket-Extensions: ,`
- `Sec-WebSocket-Extensions: "`

No extension needs to be registered or offered by the client: `activate` parses the header unconditionally, so a default `WebSocket::Driver.client` is affected. The malformed header only has to be present in a response that passes the preceding status, `Upgrade`/`Connection` and `Sec-WebSocket-Accept` checks; a malicious or compromised server, or an on-path attacker against a `ws://` connection, can satisfy these conditions.

The server-side handshake path is protected by the broad `rescue => error` around `handshake_response` in `Driver#start`, which turns a malformed extension header into a `400` response. The client path has no equivalent, which is why the `ExtensionError` rescue appears to have been intended to cover this case.

## 4. Proof of concept

Environment: Ruby 3.3.8, `websocket-driver` 0.9.2, `websocket-extensions` 0.3.0 (also reproduced with 0.2.0).

```ruby
require 'websocket/driver'
require 'base64'
require 'digest/sha1'

class FakeSocket
  attr_reader :url, :out
  def initialize(url); @url = url; @out = String.new; end
  def write(data); @out << data; end
end

GUID = '258EAFA5-E914-47DA-95CA-C5AB0DC85B11'

socket = FakeSocket.new('ws://example.com/socket')
driver = WebSocket::Driver.client(socket)
driver.start

key    = socket.out[/Sec-WebSocket-Key: (.+)\r\n/, 1]
accept = Base64.strict_encode64(Digest::SHA1.digest(key + GUID))

response = [
  'HTTP/1.1 101 Switching Protocols',
  'Upgrade: websocket',
  'Connection: Upgrade',
  "Sec-WebSocket-Accept: #{accept}",
  'Sec-WebSocket-Extensions: ;',
  '', ''
].join("\r\n")

driver.parse(response)
```

Observed result:

```
UNCAUGHT WebSocket::Extensions::Parser::ParseError: Invalid Sec-WebSocket-Extensions header: ;
  websocket-extensions-0.3.0/lib/websocket/extensions/parser.rb:73:in `parse_header'
  websocket-extensions-0.3.0/lib/websocket/extensions.rb:98:in `activate'
  websocket-driver-0.9.2/lib/websocket/driver/client.rb:132:in `validate_handshake'
  websocket-driver-0.9.2/lib/websocket/driver/client.rb:69:in `parse'
```

Expected result: the driver should reject the handshake through its normal error path, emit `:error` / `:close` with a handshake-failure message, and return from `parse` without raising. The same input on the server side produces a `400 Bad Request` rather than an exception.

End-to-end impact reproduction with the public client stack: a local TCP server that answers the client handshake with the same malformed header was connected to using `faye-websocket` 0.13.1. The exception propagated through `Faye::WebSocket::API#parse` and `Faye::WebSocket::Client::Connection#receive_data`; EventMachine stopped the reactor and the process terminated, before a 5-second timer could fire. The client also emitted a `1006` close.

## 5. Impact

A remote WebSocket server, or an on-path attacker modifying an unencrypted `ws://` handshake response, can terminate any Ruby process that uses `websocket-driver` as a client (directly or through `faye-websocket`). With EventMachine's default handling, the exception escapes the `receive_data` callback and stops the reactor, so all other client connections hosted by that process are lost; in applications that supervise or restart workers this can be repeated for sustained denial of service. The issue only affects availability: no message data, credentials or other state is exposed or modified.

## 6. Affected products

- **Ecosystem:** RubyGems
- **Package name:** websocket-driver
- **Affected versions:** >= 0.5.0, <= 0.9.2 (verified on 0.5.0, 0.6.4, 0.7.7, 0.8.2, 0.9.1 and 0.9.2 with websocket-extensions 0.1.5, 0.2.0 and 0.3.0; releases before 0.5.0 do not implement client-side extension negotiation)
- **Patched versions:** None

## 7. Severity

- **Severity:** High
- **Vector string:** CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N (8.2)

CVSS 4.0 is used because the attacker must control (or modify traffic to) the endpoint the client connects to, which is captured by `AT:P`; the availability impact is total for the reactor/process hosting the client.

## 8. Weaknesses

- CWE-248: Uncaught Exception
