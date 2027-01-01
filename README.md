<h1 align="center">
  <img src="docs/images/banner.svg" width="100%" alt="Waguri Signature">
</h1>

<p align="center">
  <strong>Crie assinaturas de e-mail com o nome, o cargo, os contatos e a identidade visual da empresa.</strong>
</p>

<p align="center">
  <a href="#primeiros-passos">Primeiros passos</a> ·
  <a href="#interface">Interface</a> ·
  <a href="#linha-de-comando">Linha de comando</a> ·
  <a href="#arquitetura">Arquitetura</a> ·
  <a href="#guias">Guias</a>
</p>

Quem entra na equipe pode preencher um formulário curto e baixar uma imagem PNG pronta para usar no e-mail. A equipe mantém logotipo, cores, fontes e contatos compartilhados em uma pasta por marca. O navegador e a linha de comando usam o mesmo gerador.

[![Assinatura da Waguri gerada no editor para computador em modo escuro](docs/telas/02-previa.webp)](docs/telas/02-previa.webp)

<details>
<summary>Como trocar a marca</summary>

Consulte a configuração da marca e veja como o gerador produz a imagem da assinatura.

[Configuração da marca](app/brand.py) · [Gerador de PNG](app/render.py)

</details>

## Primeiros passos

```sh
git clone https://github.com/mariathdev/WaguriSignature.git
cd WaguriSignature
```

Use Node.js 18 ou superior e Python 3.10 ou superior. No macOS ou Linux, execute os comandos abaixo no mesmo terminal, a partir da raiz do repositório.

```sh
python3 -m venv .venv
. .venv/bin/activate
npm ci
python -m pip install -r requirements.txt
HOST=127.0.0.1 npm start
```

Abra [o editor](http://127.0.0.1:3000). A configuração da Waguri já vem incluída. Se preferir a inicialização guiada, use [SignatureGeneratorRun.bat](SignatureGeneratorRun.bat) no Windows ou execute `bash SignatureGeneratorRun.sh` no macOS ou Linux.

1. Informe seu nome completo, cargo e e-mail. O telefone é opcional.
2. Selecione **Gerar assinatura** e confira a grafia e as quebras de linha na prévia. Se editar um campo, a prévia anterior desaparece. Gere a assinatura novamente após a correção.
3. Selecione **Baixar PNG**. Insira a imagem nas configurações de assinatura do seu aplicativo de e-mail e envie uma mensagem de teste para você.

Os contatos fazem parte da imagem. Para que o destinatário possa copiar os dados ou abrir um endereço, adicione também uma versão em texto ou links clicáveis no aplicativo de e-mail.

## Interface

| [![Campos de perfil e contato](docs/telas/01-formulario.webp)](docs/telas/01-formulario.webp) | [![Instruções para salvar a imagem e inserir a assinatura](docs/telas/04-ajuda.webp)](docs/telas/04-ajuda.webp) |
| --- | --- |
| **Assinatura** separa os dados pessoais das informações de contato. Quando a marca tem vários perfis, você pode escolher qual usar. | **Como usar** explica como gerar, baixar e inserir o PNG no e-mail. Volte ao editor para continuar. |

No [celular](docs/telas/03-celular.webp), a prévia aparece abaixo do formulário. A troca de tema afeta apenas o editor. A imagem exportada mantém as cores da marca.

## Linha de comando

Para gerar uma assinatura sem iniciar o servidor web, ative o ambiente virtual do Python e execute os comandos abaixo na raiz do projeto.

```sh
python -m app.cli --listar
python -m app.cli --marca waguri --nome "Ana Souza" --cargo Designer \
  --email ana@example.com --saida ana.png
```

Abra `ana.png` para conferir o resultado. Use `--telefone` para adicionar um número ou `--perfil` para escolher um perfil. Se você omitir `--saida`, o programa envia os bytes da imagem PNG para a saída padrão.

## Arquitetura

| Componente | Função |
| --- | --- |
| [Editor no navegador](app/public/index.html) | Carrega a marca escolhida, coleta os dados e baixa a mesma imagem exibida na prévia. |
| [Servidor Express](app/server.js) | Exibe a interface, lista as marcas em `GET /api/marcas`, fornece as configurações em `GET /api/marca` e chama o Python em `POST /api/assinatura`. |
| [Carregador de marca](app/brand.py) e [gerador de imagem](app/render.py) | Leem a configuração escolhida e usam o Pillow para posicionar textos, elementos gráficos e contatos. |
| [Linha de comando](app/cli.py) | Executa o gerador diretamente para uso em scripts ou exportações avulsas. |

O navegador envia os dados de contato ao servidor. O exemplo acima limita o acesso à própria máquina. Por padrão, `HOST` vale `0.0.0.0` e `PORT` vale `3000`. Se o servidor não encontrar o Pillow, defina `PYTHON` com o caminho do interpretador do ambiente virtual.

## Guias

- O [guia de configuração](CONFIGURATION.md) explica como definir logotipos, cores, perfis, cargos e ícones de redes sociais. Copie a pasta da [marca Waguri](brands/waguri/brand.json) dentro de `brands/` e dê outro nome à cópia.
- Para **testar outra marca**, crie `brands/yourcompany/` e abra `/?marca=yourcompany`. Inicie o servidor com `BRAND=yourcompany` para tornar essa marca o padrão.
- Para **verificar as alterações**, execute `npm test` com o ambiente virtual ativo. A [suíte de testes](tests/) verifica a implementação em Python. Para atualizar as capturas, siga as instruções de [tools/shots.py](tools/shots.py).

[Licença MIT](LICENSE.md)

<p align="center"><a href="https://waguri.dev/"><img src="docs/brand/waguri-mark.svg" alt="" width="17" height="19"></a> &nbsp;<sub>Desenvolvido por <a href="https://waguri.dev/">Waguri.dev</a></sub></p>
