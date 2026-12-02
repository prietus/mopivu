# mopivu

Levels of what [Mopidy](https://mopidy.com) is playing, sent over the
network, so a VU meter can run on another machine.

It is [mpdvu](https://github.com/prietus/mpdvu) for Mopidy: it speaks the
same protocol, word for word, so whatever draws the levels of one draws the
levels of the other.

Mopidy plays through a GStreamer pipeline, and a `tee` in it can send a copy
of the audio to a UDP port of the server's own machine. mopivu takes that
copy, works out the peak and the RMS level of each channel some 25 times a
second, and sends just those numbers over UDP to whoever asks; and, for those
who want a spectrum instead of a VU meter, how loud each band of frequencies
is. The audio itself never leaves the server.

## Setting it up

On the machine Mopidy runs on, make the `output` of `[audio]` in
`mopidy.conf` a `tee` with two branches, the one you had and a copy for
mopivu, and restart Mopidy. If it was `autoaudiosink` (the default):

```
[audio]
output = tee name=t  t. ! queue ! autoaudiosink  t. ! queue leaky=downstream max-size-time=3000000000 max-size-buffers=0 max-size-bytes=0 ! audioconvert ! audioresample ! audio/x-raw,format=S16LE,rate=44100,channels=2 ! udpsink host=127.0.0.1 port=6602 async=false
```

The caps fix what is sent whatever is being played, so mopivu always knows
how to read it. Only the copy is converted, which costs the server some CPU;
what goes to the sound card does not change. The queue of the copy is
`leaky`, so it can never hold the music back, and nothing happens to Mopidy
if mopivu is not running: the datagrams are simply lost.

Leave `sync` alone on that `udpsink` (it is on unless you turn it off): it
makes each piece of audio leave at the moment it sounds, so the needles move
with the music. With `sync=false` they would move up to a second early.

Then build and run mopivu there:

```sh
cargo build --release
sudo install -m755 target/release/mopivu /usr/local/bin/
sudo install -m644 contrib/mopivu.service /etc/systemd/system/
sudo systemctl enable --now mopivu
```

It has no dependencies besides Rust's standard library.

Where Mopidy runs as a user service (`systemctl --user`), use the user unit
instead, which expects the program in `~/.local/bin`:

```sh
install -Dm755 target/release/mopivu ~/.local/bin/mopivu
install -Dm644 contrib/mopivu.user.service ~/.config/systemd/user/mopivu.service
systemctl --user enable --now mopivu
```

To build on another machine for an x86_64 server, as a static binary:

```sh
rustup target add x86_64-unknown-linux-musl
RUSTFLAGS="-C linker=rust-lld" cargo build --release --target x86_64-unknown-linux-musl
```

## Options

| Option | Default | |
|---|---|---|
| `--audio ADDR` | `127.0.0.1:6602` | where Mopidy's `udpsink` sends the audio |
| `--format F` | `44100:16:2` | its format: rate, bits (`16`, `24`, `32` or `f`) and channels |
| `--listen ADDR` | `0.0.0.0:6601` | where to wait for clients |
| `--rate N` | `25` | messages a second, 5 to 60 |

The bits of `--format` are these formats in the caps of the pipeline: `16`
is `S16LE`, `24` is `S24_32LE`, `32` is `S32LE` and `f` is `F32LE`.

While Mopidy is paused or stopped no audio comes; mopivu sends one message of
silence and waits for it to come again.

## Protocol

That of mpdvu. One text datagram each way, over UDP.

A client sends `mpdvu 1 subscribe` and keeps sending it every few seconds; a
client that has not asked for 10 seconds is forgotten. While subscribed it
receives

```
mpdvu 1 <sequence> <peak> <rms> [<peak> <rms> ...]
```

with a pair per channel, linear, from 0 to 1.

A client that asks with `mpdvu 1 subscribe bands` also receives the spectrum:

```
mpdvu-bands 1 <sequence> <level> <level> ...
```

28 bands, low notes first, as wide as each other to the ear, from 45 Hz to
16 kHz; each from 0 to 1 on a scale of decibels (-54 dB to -6 dB), ready to
be drawn as bars. The spectrum is only worked out while somebody asks for it.

A client that adds `scope` (`mpdvu 1 subscribe scope`, or `bands scope` for
both) also receives the stereo image:

```
mpdvu-scope 1 <sequence> <correlation> <left> <right> <left> <right> ...
```

The correlation says how alike the two channels are: 1 when they are the same
(mono), around 0 when they have nothing to do with each other, -1 when one is
the other upside down. After it come 64 frames of the audio, taken at even
steps, linear, from -1 to 1: drawn left against right they make a goniometer.
Like the spectrum, it is only worked out while somebody asks for it.

To try it by hand:

```sh
echo 'mpdvu 1 subscribe' | nc -u server 6601
```

Anyone who can reach the port can read the levels (and nothing else): there
is no password. Keep it to your own network.

## License

MIT
