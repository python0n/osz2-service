# osz2-service

Small HTTP service used by the beatmap submission (BSS) of
[our bancho.py-ex](https://github.com/python0n/bancho.py-ex), the osu! server behind [taksiegra](https://osu.taksiegra.ovh).
When a map is uploaded from the osu! editor, bancho sends the files here to have them unpacked and read.

This fork keeps the code as it is. The work was done by
[waffle](https://github.com/Waffle-osu/osz2-service) and Lekuru, who adapted it for Titanic.

## Endpoints

| Request | What it does |
| --- | --- |
| `POST /osz2/decrypt` | takes an encrypted `.osz2` and gives back its files, metadata and what is in each `.osu` |
| `POST /osz2/patch` | applies a patch sent by the editor to the previous `.osz2` |
| `POST /osu/parse` | reads one `.osu` file: names, difficulty settings, length, BPM and max combo |

Uploads up to 100 MB are accepted.

## Running

```bash
docker build -t osz2-service .
docker run --rm -p 127.0.0.1:8080:8080 osz2-service
```

There is no login or key, so don't open the port to the internet. On our server only bancho can reach it, over the
Docker network (`OSZ2_SERVICE_URL=http://osz2-service:8080`).

## License

GPL-3.0, see [LICENSE](LICENSE).
