# The request hook

Every layer that builds a request can
also take a block: `WebApi.new`, `#add`,
and the endpoint call itself. The block
is the request hook. It runs once per
request, after the request is final —
URL built, data encoded, headers merged
— and before anything is sent.

The nearest block wins. A block given at
the call site replaces the endpoint's,
which replaces the client's; they do not
chain.

```ruby
api = WebApi.new('https://api.example.org/v1/')
api.add(:items, 'items/')

api.items { warn it.url }
# https://api.example.org/v1/items/
```

That is the hook's main job: tracing.
When a request surprises you, the hook
shows you exactly what was about to go
to `Net::HTTP`, without a proxy or a
packet capture.

## What it receives

The block receives one argument, a small
struct describing the finished request:

- `url` — the full URL as built, before
  the query string is appended
- `type` — the HTTP verb, as a Symbol
- `data` — the merged data Hash
- `header` — the merged header Hash
- `dumper` — the body dumper in effect
- `scheme`, `host`, `port` — from the URL
- `uri` — the request URI actually sent,
  query string included
- `payload` — the encoded body, or the
  query string for bodyless verbs

Two options are not on the struct:
`timeout:` and `verify_ssl:` configure
the connection rather than the request,
so the hook cannot see them.

## It sees credentials, on purpose

The hook is an explicit tracing seam, so
it answers honestly. If the base URL
carries userinfo, `it.url` contains it in
plain text. If you set an `Authorization`
header, it is there in `it.header`,
alongside the Basic header WebApi builds
from URL userinfo.

That is the point of the seam — you asked
to see the exact request — but it means
hook output is only as safe as where you
send it. `warn it.url` to your own
terminal while debugging is one thing;
logging every request to a file or a log
service is another, because the log then
holds your credentials. The accidental
paths stay guarded: the struct's own
`inspect` doesn't list its fields, and
the client's `inspect` redacts userinfo
and hides headers.

## Observe, and tweak headers

The hook is for looking, not rewriting.
The struct's fields are write-once, so
reassigning one raises `FrozenError`:

```ruby
api.items { |it| it.url = 'https://elsewhere/' }
# FrozenError: can't modify CRStruct method: :url
```

Mutating `it.data` is allowed but
pointless: the payload and query string
were already encoded from it, so the
change never reaches the wire.

The one live part is `it.header`. It is
the actual Hash that will be handed to
`Net::HTTP`, so a header added or changed
in the hook is sent:

```ruby
api.items { |it| it.header['X-Trace'] = 'on' }
```

That makes the hook a reasonable place
for a per-request header computed at send
time, such as a signature or a request
id, as long as you remember it runs after
everything else is settled.

## Skipping a request with `break`

A block given at the call site can
`break`, which skips the request entirely
and makes the call return the break
value:

```ruby
result = api.items { break :skipped }
result #=> :skipped
```

No request is sent. This is handy for a
dry run: trace with the hook, break
before dispatch, and nothing leaves the
process.

A block stored from `WebApi.new` or
`#add` cannot do this. It outlives the
method that received it, so `break`
inside it raises `LocalJumpError` when
the hook runs. That is standard Ruby
`Proc` behavior, not a WebApi rule: only
a block still inside its defining method
can break out of it.
