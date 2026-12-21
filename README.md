[![Библиотека райтапов BSUIR CTF 2026 · DataCity](wiki/static/brand/share.jpg)](https://kotru21.github.io/ctf-writeups/)

<h2 align="center"><a href="https://kotru21.github.io/ctf-writeups/">Открыть каталог →</a></h2>

<p align="center">
  <a href="https://kotru21.github.io/ctf-writeups/list/">Список</a> &nbsp;·&nbsp;
  <a href="https://kotru21.github.io/ctf-writeups/saved/">Избранное</a> &nbsp;·&nbsp;
  <a href="https://github.com/kotru21/ctf-writeups/wiki">GitHub Wiki</a>
</p>

<p align="center">
  Ищите разборы заданий <strong>BSUIR CTF 2026</strong> по названию, коду или направлению.
</p>

<div align="center">

| На GitHub | На сайте |
|:---|---:|
| [**Web**](writeups/magic-city-web/README.md) · Бар «Magic City» | [16 райтапов](https://kotru21.github.io/ctf-writeups/category/magic-city-web/) |
| [**Crypto**](writeups/zabytaya-biblioteka-crypto/README.md) · Забытая библиотека | [3 райтапа](https://kotru21.github.io/ctf-writeups/category/zabytaya-biblioteka-crypto/) |
| [**Reverse**](writeups/iron-heart-reverse/README.md) · Гараж «Iron Heart» | [4 райтапа](https://kotru21.github.io/ctf-writeups/category/iron-heart-reverse/) |
| [**Stego**](writeups/glitch-art-stego/README.md) · Галерея «Glitch Art» | [3 райтапа](https://kotru21.github.io/ctf-writeups/category/glitch-art-stego/) |
| [**OSINT**](writeups/the-eye-osint/README.md) · Крыша «The Eye» | [3 райтапа](https://kotru21.github.io/ctf-writeups/category/the-eye-osint/) |
| [**PWN**](writeups/kollektor-pwn/README.md) · Коллектор | [2 райтапа](https://kotru21.github.io/ctf-writeups/category/kollektor-pwn/) |
| [**Forensics**](writeups/kiber-morg-forensics/README.md) · Кибер-морг | [2 райтапа](https://kotru21.github.io/ctf-writeups/category/kiber-morg-forensics/) |
| [**MISC**](writeups/arkada-misc/README.md) · Аркада | [3 райтапа](https://kotru21.github.io/ctf-writeups/category/arkada-misc/) |
| [**AI**](writeups/synapse-ai/README.md) · Лаборатория «Synapse» | [4 райтапа](https://kotru21.github.io/ctf-writeups/category/synapse-ai/) |
| [**Все файлы**](writeups/) | [**40 райтапов**](https://kotru21.github.io/ctf-writeups/list/) |

</div>

<details>
<summary><strong>Локальный запуск библиотеки</strong></summary>

На Linux и macOS запустите эти команды из корня репозитория.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r wiki/requirements.txt
.venv/bin/python wiki/app.py
```

Откройте [локальную библиотеку](http://127.0.0.1:8000/). Она читает файлы из [writeups](writeups/). Сами задания запускать не нужно.

</details>

> [!CAUTION]
> [Веб-задания](challenges/web/) содержат намеренные уязвимости. Запускайте их только локально в изолированной среде и не используйте настоящие пароли.
