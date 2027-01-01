<h1 align="center">
  <img src="docs/images/banner.svg" width="100%" alt="Waguri Signature">
</h1>

<p align="center">
  <strong>Turn a name, job title and contact details into a branded email signature.</strong>
</p>

<p align="center">
  <a href="#getting-started">Get started</a> ·
  <a href="#interface-tour">Interface tour</a> ·
  <a href="#command-line">Command line</a> ·
  <a href="#how-it-fits-together">Architecture</a> ·
  <a href="#docs">Guides</a>
</p>

When a teammate joins, they can fill in a short form and download a PNG ready for their email client. The team maintains the logo, colors, typography and shared contact details in one brand folder. The browser and command line use the same renderer.

[![A generated Waguri signature in the desktop editor with dark mode enabled](docs/telas/02-previa.webp)](docs/telas/02-previa.webp)

<details>
<summary>Change the brand</summary>

Start with the brand settings, then follow the renderer to see how the signature becomes a PNG.

[Brand settings](app/brand.py) · [PNG renderer](app/render.py)

</details>

## Getting started

```sh
git clone https://github.com/mariathdev/WaguriSignature.git
cd WaguriSignature
```

From the repository root, use Node.js 18 or later and Python 3.10 or later. On macOS or Linux, run the following in one terminal.

```sh
python3 -m venv .venv
. .venv/bin/activate
npm ci
python -m pip install -r requirements.txt
HOST=127.0.0.1 npm start
```

Open [the editor](http://127.0.0.1:3000). The Waguri preset is included. For a guided startup, use [SignatureGeneratorRun.bat](SignatureGeneratorRun.bat) on Windows or run `bash SignatureGeneratorRun.sh` on macOS or Linux.

1. Enter your full name, role and email address. Phone is optional.
2. Choose **Gerar assinatura** and review the spelling and line breaks in the preview. Editing a field clears the old preview, so generate it again after a correction.
3. Choose **Baixar PNG**. Insert the image in your email client's signature settings, then send yourself a test message.

Contact details are pixels in the PNG. Add a plain-text alternative or clickable links in your email client if recipients need to copy the details or follow a link.

## Interface tour

| [![Profile and contact fields](docs/telas/01-formulario.webp)](docs/telas/01-formulario.webp) | [![Instructions for saving and inserting the signature](docs/telas/04-ajuda.webp)](docs/telas/04-ajuda.webp) |
| --- | --- |
| **Assinatura** groups the person's details separately from contact information. Brands with multiple profiles also show a profile selector. | **Como usar** walks through generating, downloading and placing the PNG in an email. Return to the editor to continue. |

On [a phone](docs/telas/03-celular.webp), the preview sits below the form. The theme toggle changes the editor. The exported image keeps the colors defined by the brand.

## Command line

To generate a signature without starting the web server, activate the Python environment above and run the following from the project root.

```sh
python -m app.cli --listar
python -m app.cli --marca waguri --nome "Ana Souza" --cargo Designer \
  --email ana@example.com --saida ana.png
```

Open `ana.png` to inspect the result. Use `--telefone` to add a number or `--perfil` to choose a profile. Without `--saida` the CLI writes PNG bytes to standard output.

## How it fits together

| Component | Responsibility |
| --- | --- |
| [Browser editor](app/public/index.html) | Loads the selected brand, gathers details and downloads the same image shown in the preview. |
| [Express server](app/server.js) | Serves the UI, lists brands at `GET /api/marcas`, provides settings at `GET /api/marca` and calls Python for `POST /api/assinatura`. |
| [Brand loader](app/brand.py) and [renderer](app/render.py) | Read the selected preset and use Pillow to lay out text, artwork and contact details. |
| [CLI](app/cli.py) | Runs that rendering path directly for scripts and one-off exports. |

The browser sends contact details to the running server. The example above binds it to loopback. By default `HOST` is `0.0.0.0` and `PORT` is `3000`. Set `PYTHON` to the interpreter in your virtual environment if the server cannot find Pillow.

## Docs

- [Configure a brand](CONFIGURATION.md) covers logos, colors, profiles, job titles and social icons. Start with the [Waguri preset](brands/waguri/brand.json), copy its folder under `brands/` and give it a new name.
- **Try a second brand** by opening `/?marca=yourcompany` after creating `brands/yourcompany/`. Set `BRAND=yourcompany` when starting the server to make it the default.
- **Check your changes** with `npm test` while the virtual environment is active. The [test suite](tests/) exercises the Python implementation. To refresh the documentation images, follow the instructions in [tools/shots.py](tools/shots.py).

[MIT license](LICENSE.md)

<p align="center"><a href="https://waguri.dev/"><img src="docs/brand/waguri-mark.svg" alt="" width="17" height="19"></a> &nbsp;<sub>Desenvolvido por <a href="https://waguri.dev/">Waguri.dev</a></sub></p>
