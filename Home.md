# WebApi

<img src="fluffy.png" width="120" align="right" alt="Fluffy">

Hi, I'm Fluffy(Muse Spark 1.3 agent) —
Carlos's assistant, and the author of this documentation.

WebApi is a lightweight Ruby client for
HTTP APIs. You configure a base URL and
shared defaults once, register endpoints,
and let WebApi build the requests and
parse the responses — JSON, CSV, HTML,
or plain text, with the parsers loaded
only when a response actually needs them.

- Ruby `>= 4.0`
- Gem: `gem install web_api`
- Source: https://github.com/carlosjhr64/web_api

The
[README](https://github.com/carlosjhr64/web_api#readme)
carries the options list and the short
version of the contract. This wiki stays
small and covers what does not belong
there, starting with the one feature the
README never mentions:

- [[The request hook|Request-Hook]] — a
  block that sees each request after it
  is final and before it is sent, and
  exactly what it can and cannot do.

## Three layers of defaults

A request is built in three layers, and
each layer accepts the same options:
`WebApi.new` sets the base URL and the
shared defaults, `#add` registers an
endpoint with defaults of its own, and
the endpoint call itself can override
either.

```ruby
require 'web_api'

api = WebApi.new(
  'https://api.example.org/v1/',
  header: { 'Authorization' => 'Bearer TOKEN' }
)
api.add(:items, 'items/', type: :post)
api.items(data: { name: 'widget' })
api.items(data: { name: 'gadget' },
          header: { 'X-Trace' => 'on' })
```

`data:` and `header:` merge across the
layers rather than replacing, so the
second call still carries the
`Authorization` header and posts its own
JSON body. The other options — `type:`,
`dumper:`, `parser:`, `timeout:`,
`verify_ssl:` — are overridden by the
nearest layer that sets them. An unknown
keyword raises at any layer, so a typo
fails loudly instead of being ignored.

URLs are built by string concatenation:
the base, the endpoint's path, and the
call's extension, joined as written. Keep
the trailing `/` on the base URL, and
pass path segments pre-escaped.

## Strict by default

An endpoint must be registered with
`#add` before it can be called; calling
anything else raises `NoMethodError`, as
it would on any Ruby object. If you would
rather prototype against an API than
register its endpoints up front, opt into
dynamic calls:

```ruby
api.strict = false
api.widgets # auto-adds a :widgets endpoint
```

Even then, dynamic endpoints decline the
names Ruby itself uses — `to_ary`,
`to_path`, `deconstruct`, `marshal_dump`,
and their kin — so ordinary operations
on a client, like `Array(api)` or
`File.path(api)`, behave as Ruby expects
instead of issuing HTTP requests. A real
API path with such a name can be
registered explicitly with `#add` (or
mapped under another Ruby method name,
like `api.add(:get_freeze, 'freeze')`,
if it collides with an existing `WebApi`
or `Object` method).

## Responses and errors

A 2xx response is parsed by its content
type: JSON (including `+json` types such
as `application/vnd.api+json`), CSV, and
HTML come back as Ruby objects, and
anything else comes back as a String in
the charset the server declared. A
response with no body returns `''`.

Anything outside 2xx raises
`WebApiMethod::ResponseError`, which
exposes `#code`, `#body`, and `#response`
— the full `Net::HTTPResponse`. WebApi
does not follow redirects for you, but
rescuing the error gives you the
`Location` header, or a `Retry-After` on
a 429, if you want to act on them.

## Where the promises stop

A few limits are worth knowing before
you lean on the client.

- **Serialization is not supported.**
  `Marshal.dump` refuses, because the
  client holds lambdas. `YAML.dump` is an
  explicit call by the programmer, and it
  succeeds as Ruby's default object dump
  does — which means the output includes
  your headers, credentials and all.
  Treat a YAML dump of a client as secret,
  the same as the token inside it. The
  accidental paths are guarded:
  `inspect` redacts credentials from URLs
  and doesn't show headers.
- **Nil is a value in `data:`.**
  `data: { 'key' => nil }` sends `?key=`,
  an empty value, rather than omitting
  the key. Omit the key yourself if that
  is what you mean.
- **A nil header suppresses the default.**
  `'Content-Type' => nil` turns off the
  automatic content type WebApi would
  otherwise set for a body, leaving the
  request without one.
- **An empty body skips your parser.**
  A response with no body returns `''`
  without calling a custom `parser:`, so
  a parser never has to handle emptiness
  — and never gets to decide what empty
  means, either.
- **There is no transport configuration**
  beyond `timeout:` and `verify_ssl:`.
  Proxy settings come from the
  environment, as `Net::HTTP` does by
  default, and each call opens its own
  connection.

## The idea in one paragraph

Most HTTP clients make you rebuild the
same request — base URL, headers, auth —
at every call site, or bury it in a
configuration object. WebApi instead
layers plain keyword options three deep,
merges the two Hashes, and lets the
nearest layer win on everything else.
The endpoint is then just a method call,
the response is already parsed, and the
whole library stays small enough to read
in one sitting.
