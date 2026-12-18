# Site do Centro de Física do Porto

Site estático feito com [Eleventy](https://www.11ty.dev/) e publicado automaticamente no GitHub Pages.
O conteúdo está todo em ficheiros de texto simples (YAML) na pasta `content/`, por isso não é preciso
mexer em HTML para atualizar pessoas, áreas ou projetos.

## Estrutura

```
content/
  seminars.yml      seminários
  site.yml          nome, texto "about", morada, email do centro
  areas.yml         áreas de investigação (texto, tópicos, cor, ordem)
  projects.yml      projetos
  join.yml          secção "Join us" da página Contact: vagas abertas, formas de entrar, como contactar
  people/*.yml      um ficheiro por pessoa
src/                modelos das páginas (HTML/Nunjucks) e CSS
  news/*.md         notícias (uma por ficheiro)
  assets/people/    fotografias
tools/import_form.py  importa respostas novas do Google Form
.github/workflows/deploy.yml  publica o site a cada alteração
```

## Publicar no GitHub (uma vez)

1. Criar um repositório no GitHub (por exemplo `cfp-site`, de preferência numa organização do centro) e enviar esta pasta.
2. No repositório: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. Cada `push` para `main` compila e publica o site. O endereço fica `https://<utilizador>.github.io/<repositório>/`.
4. Domínio próprio (opcional, por exemplo `cfp.fc.up.pt`): em **Settings → Pages → Custom domain**; o registo DNS tem de ser criado pelos serviços informáticos da FCUP.

## Tarefas comuns

**Editar um perfil** – abrir `content/people/<nome>.yml` (dá para editar diretamente no site do GitHub, no ícone do lápis) e gravar. O site atualiza-se em 1–2 minutos.

**Logótipos** – ficheiros em `src/assets/logos/` (PNG, SVG, JPG ou WebP; o site encontra-os pelo nome):
- `cfp.png` – barra "Centro de Física do Porto", no topo de todas as páginas;
- `cfp-icon.png` – ícone do separador do browser;
- `cfp-full.jpg` – logótipo completo, na secção "About the centre" da página inicial;
- `cf-um-up.png`, `lapmet.png`, `fct.png` – instituições no rodapé ("Affiliations & funding") e na secção "About"; se o ficheiro não existir, aparece o nome em texto (é o caso do LaPMET e da FCT por agora).
Para fundos escuros (topo do tema escuro, rodapé, modo escuro do sistema) o site usa a versão `<nome>-white.png` quando existe (fundo transparente, letras claras): já há `cfp-white.png` e `cf-um-up-white.png`; para o LaPMET e a FCT, juntar `lapmet-white.png` e `fct-white.png`.
Para trocar um logótipo basta substituir o ficheiro, mantendo o nome.

**Texto "About the centre" e instituições** – em `content/site.yml`: `affiliation` (Markdown, com links `[texto](https://...)`), `partners` (nome, link, logótipo, frase) e `funding` (frase e referência do financiamento FCT).

**Fotografias** – há duas maneiras:
- pôr o link da imagem no perfil (`photo: https://...`); ao publicar, o GitHub descarrega-a para `src/assets/people/<nome-do-ficheiro>.jpg` (script `tools/fetch_photos.py`) e o site passa a usar a cópia local;
- ou colocar diretamente a imagem (quadrada, ~400×400 px) em `src/assets/people/` com o mesmo nome do ficheiro do perfil, por exemplo `vasco-goncalves.jpg`. Se a foto não carregar, aparecem as iniciais.

Também é possível escrever o caminho explicitamente no perfil:
```yaml
photo: /assets/people/vasco-goncalves.jpg
```

**Adicionar uma pessoa** – copiar um ficheiro existente em `content/people/`, mudar o nome do ficheiro e o conteúdo. Campos:

| Campo | Obrigatório | Notas |
|---|---|---|
| `name` | sim | nome a mostrar |
| `category` | sim | `faculty`, `researcher`, `phd` ou `msc` |
| `areas` | sim | ids de `content/areas.yml`, ex. `[quantum-materials]` |
| `keywords`, `affiliation`, `email`, `office`, `orcid`, `links`, `photo`, `bio`, `publications` | não | |
| `member_since` | não | ano de entrada no CFP; artigos anteriores não contam como publicações do centro (preenchido a partir das listas da equipa, desde 2017) |
| `visual` | não | animação no topo do perfil: `bootstrap`, `dirac`, `cosmos`, `lensing`, `bloch`, `chain`, `solitons`, ou `false` para nenhuma; se faltar, é escolhida pelas palavras-chave |
| `featured` | não | até 3 trabalhos em destaque no topo do perfil (DOI, link ou palavras do título); se faltar, usa as "Selected publications" |
| `pending: true` | não | mostra "Profile coming soon" e não cria página individual |

**Remover uma pessoa** (saída do centro) – apagar o ficheiro dela em `content/people/`.

**Importar respostas novas do formulário** – descarregar as respostas do Google Form em `.xlsx` e correr:
```bash
pip install openpyxl pyyaml
python3 tools/import_form.py "respostas.xlsx"
```
Só cria perfis novos ou substitui os que ainda estão `pending: true`; perfis já editados à mão não são tocados.
Se o nome no formulário for diferente do nome do ficheiro provisório (ex. "José Guilherme Matos" vs `jose-matos.yml`), apagar o provisório.
Depois, rever o ficheiro criado: traduzir a bio se vier em português e acrescentar `title`/`journal` aos artigos.

**Seminários e journal clubs** – o site junta três fontes: `content/seminars.yml`, a tabela `content/seminars.csv` (editável no GitHub, uma linha por sessão) e uma Google Sheet publicada em CSV, cujo link fica em `content/site.yml` (`seminars: sheet_csv:`). Colunas: `date` (AAAA-MM-DD), `time`, `type` (Journal club, Seminar, Colloquium), `speaker`, `affiliation`, `title`, `abstract`, `room`, `online`, `area`, `paper`, `slides`, `video`. O site separa sozinho os próximos dos passados e, se `video` estiver vazio, procura no canal de YouTube a gravação (título com o apelido do orador, até 45 dias depois). A última cópia da folha fica guardada, por isso uma folha apagada ou offline não esvazia a lista.

**Publicar uma notícia** – criar um ficheiro em `src/news/`, por exemplo `2026-10-premio.md`:
```markdown
---
title: Título da notícia
date: 2026-10-05
summary: Uma frase que aparece no cartão da notícia.
area: quantum-materials   # opcional; dá a cor da área
---
Texto da notícia em Markdown. **Negrito**, [links](https://...), listas com "-".
```

**Lista completa de publicações** – é gerada sozinha a cada compilação (todas as noites) a partir do [OpenAlex](https://openalex.org), que liga os artigos aos ORCID. Entra um artigo quando o membro do CFP está identificado pelo ORCID e a afiliação impressa no artigo corresponde a um dos padrões em `content/site.yml` (`publications.affiliation_patterns`): Centro de Física do Porto, CF-UM-UP, etc. Artigos só com "Departamento de Física e Astronomia, FCUP" não entram; para os incluir, acrescentar um padrão como `"faculdade de ciencias.{0,40}universidade do porto"`. Quem não tem ORCID no perfil (campo `orcid:`) não aparece nesta lista. O relatório de quantos artigos entraram por pessoa aparece no registo da compilação (separador Actions do GitHub).

**Corrigir um autor trocado pelo OpenAlex** – às vezes o OpenAlex atribui a autoria de um membro a outra pessoa (nome errado e artigo ausente do perfil). Acrescentar uma entrada em `content/author-fixes.yml` com o DOI do artigo (para arXiv, `10.48550/arxiv.XXXX.XXXXX`), o nome tal como aparece no site (`openalex_name`) e o nome do ficheiro do perfil (`member`). A correção definitiva é o membro confirmar o artigo no seu registo ORCID.

**Corrigir o nome de uma revista** – o OpenAlex às vezes dá nomes estranhos ("Physical review. B./Physical review. B", "arXiv (Cornell University)"). Os casos comuns são corrigidos sozinhos; para outros, acrescentar uma linha em `content/venue-names.yml` (nome errado: nome certo).

**Vídeos do YouTube** – os vídeos mais recentes do canal aparecem sozinhos na página inicial e em News & Seminars (o site lê o canal cada vez que é compilado, todas as noites). O canal está definido em `content/site.yml`. Para ligar um seminário à gravação, acrescentar `video: https://www.youtube.com/watch?v=...` à entrada em `content/seminars.yml`.

**Anunciar uma vaga (bolsa de doutoramento, pós-doc, tese de mestrado…)** – aparece na secção "Join us" da página Contact. Acrescentar uma entrada em `positions:` no ficheiro `content/join.yml` (há um exemplo comentado no próprio ficheiro: título, tipo, área, contacto, prazo, link e texto). A vaga sai sozinha da página no dia a seguir ao prazo. Sem vagas, a página mostra a mensagem de `no_positions:`. A lista de orientadores por área é gerada a partir dos perfis (docentes e investigadores).

**Alterar textos das áreas ou a página inicial** – `content/areas.yml` e `content/site.yml`.

## Alojar na FCUP (servidor estático)

O site é estático (só HTML, CSS, JavaScript e imagens): não precisa de PHP, MySQL nem WordPress.

- **Cópia pronta a publicar** – todas as noites, e a cada alteração, o GitHub gera uma cópia com ligações relativas no ramo `fcup` do repositório. Funciona em qualquer pasta do servidor (por exemplo `www.fc.up.pt/cfp/`) e também aberta diretamente do disco. Para a descarregar: <https://github.com/cFPTESTE/CFP-TestSIte2/archive/refs/heads/fcup.zip>. Basta copiar o conteúdo do zip para a pasta do servidor, substituindo o que lá estiver.
- **Atualização automática (opcional)** – se os serviços da FCUP derem um acesso SFTP à pasta do site, criar no GitHub (Settings › Secrets and variables › Actions) os segredos `FCUP_HOST`, `FCUP_USER`, `FCUP_PASSWORD` e `FCUP_DIR` (a pasta no servidor). A partir daí o GitHub envia a cópia nova para a FCUP todas as noites, e as publicações, seminários e vídeos atualizam-se sozinhos como hoje. Sem esse acesso, é preciso repetir a cópia à mão quando houver alterações.
- As alterações de conteúdo fazem-se sempre no ramo `main` (ficheiros em `content/`), nunca nos ficheiros da cópia.

## Trabalhar no computador (opcional)

```bash
npm install
npm run serve     # abre http://localhost:8080 e atualiza ao gravar
npm run build     # gera a pasta _site/
```
