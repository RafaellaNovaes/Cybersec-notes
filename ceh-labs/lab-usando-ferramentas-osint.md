---
description: >-
  OSINT (Open-Source Intelligence) é a prática de coletar informações a partir
  de fontes publicamente disponíveis.
---

# Lab – Usando Ferramentas OSINT

Em um teste de intrusão ou em uma operação de Red Team, ela apoia a fase de **reconhecimento passivo**: construir um panorama do alvo (domínios, hosts, tecnologias, endereços de e-mail, dados vazados) sem atacá-lo diretamente.

Este laboratório aborda três grupos de ferramentas:

| Ferramenta                    | Finalidade                                                                   |
| ----------------------------- | ---------------------------------------------------------------------------- |
| OSINT Framework / WhatsMyName | Descobrir recursos OSINT e enumerar nomes de usuário em diversas plataformas |
| SpiderFoot                    | Coleta OSINT automatizada, baseada em módulos, com interface web             |
| Recon-ng                      | Framework modular de reconhecimento operado pela linha de comando            |

### 1. Escopo e autorização

\{% hint style="warning" %\} Foram analisados apenas os ativos que o curso designa explicitamente como alvos: **h4cker.org** e **hackxor.net**. Executar varreduras ativas contra sistemas sem permissão pode ser ilegal. Sempre que possível, foram priorizados casos de uso passivos. \{% endhint %\}

### 2. Objetivos

* Identificar recursos OSINT públicos e serviços de enumeração de usernames.
* Executar e interpretar varreduras do SpiderFoot, incluindo módulos que dependem de API.
* Usar workspaces do Recon-ng, instalar módulos do marketplace e consultar resultados.
* Descobrir arquivos interessantes em um alvo web.
* Analisar os resultados pela interface Recon-web.

### 3. Parte 1 – Recursos OSINT

#### 3.1 OSINT Framework e WhatsMyName

1. Acesso a **osintframework.com** e navegação por _Username → Username Search Engines → WhatsMyName_.
2. Acesso a **whatsmyname.app**, envio de usernames e análise da tabela de resultados (exportável em CSV/PDF).

Resultados do WhatsMyName

#### 3.2 Recurso SMART

O link `smart.myosint.training`, indicado no laboratório, estava indisponível no momento do teste. Foram usados recursos equivalentes: as coleções OSINT publicadas em **start.me/osint** e as categorias do OSINT Framework para pesquisa de username, e-mail e domínio.

#### 3.3 Reflexão – valor da enumeração de usernames

> A enumeração de usernames permite mapear as contas de pessoas-chave em várias plataformas. Isso revela informações pessoais, hábitos e interesses, e favorece engenharia social e credential stuffing. Outros sites também podem ser vulneráveis, o que pode expor senhas, endereços ou telefones.

### 4. Parte 2 – SpiderFoot

#### 4.1 Iniciando o serviço

bash

```bash
spiderfoot -l 127.0.0.1:5001
```

A interface web fica disponível em `http://127.0.0.1:5001`.

#### 4.2 Varredura 1 – caso de uso Footprint

* **Alvo:** `h4cker.org`
* **Caso de uso:** Footprint (o caso "All" pode realizar varredura ativa e foi evitado; "Passive" é a opção mais segura).

Durante a varredura, o resumo mostrou cerca de **7.680 elementos totais** e **3.921 únicos**, com 709 erros. Os erros eram esperados: muitos módulos exigem uma chave de API que ainda não havia sido configurada.

Resumo da varredura do SpiderFoot

Tipos de dados relevantes encontrados:

| Tipo de dado                                            | Por que importa                                 |
| ------------------------------------------------------- | ----------------------------------------------- |
| Internet Name / IP Address                              | Hostnames e infraestrutura relacionados ao alvo |
| Co-Hosted Site                                          | Outros sites no mesmo servidor                  |
| Domain Whois / registros DNS                            | Dados de registro e configuração de e-mail      |
| Public Code Repository, Social Media Presence, Username | Contas e exposição fora do domínio principal    |

#### 4.3 Módulos com chave de API

Foram analisados quatro módulos do laboratório. Chaves foram registradas para os três que ofereciam plano gratuito.

| Módulo        | Tipo de informação                                   | Chave de API                |
| ------------- | ---------------------------------------------------- | --------------------------- |
| BuiltWith     | Tecnologias web em uso (CMS, frameworks, servidores) | Cadastro gratuito           |
| Hunter.io     | Endereços de e-mail associados a um domínio          | Cadastro gratuito           |
| IntelligenceX | Vazamentos, pastes, dark web e histórico de WHOIS    | Cadastro gratuito           |
| Onion.link    | Busca em sites `.onion`                              | Não obtida (ver observação) |

**Onion.link:** o módulo exige uma chave da Google Custom Search API e um Search Engine ID. O Google fechou a Custom Search JSON API para novos clientes em 2026 e prevê descontinuá-la em 1º de janeiro de 2027, por isso não foi possível criar uma chave com uma conta nova.

**Obs**: Nunca publicar chaves de API. As chaves foram configuradas apenas nas configurações dos módulos do SpiderFoot e foram omitidas intencionalmente desta documentação.

#### 4.4 Varredura 2 – apenas módulos de API

Uma segunda varredura foi criada pela aba **By Module**, selecionando somente `sfp_builtwith`, `sfp_hunter` e `sfp_intelx` contra `h4cker.org`.

**Primeira tentativa (0 resultados úteis).** A varredura terminou em cerca de dois segundos, retornando apenas o domínio e o hostname. O log do SpiderFoot explicou o motivo:

| Módulo          | Evidência no log                                                       | Causa                                                                                         |
| --------------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `sfp_intelx`    | POST para `2.intelx.io` retornou 0 bytes; falha ao interpretar o JSON  | Contas gratuitas usam outro endpoint de API                                                   |
| `sfp_builtwith` | Resposta de apenas 67 bytes; campos `Results`/`Relationships` ausentes | A API devolveu uma mensagem de erro em vez de dados, compatível com limites do plano gratuito |
| `sfp_hunter`    | Requisição concluída sem erro                                          | Funcionou, mas não retornou dados relevantes para o domínio                                   |

**Correção.** Em _Settings → sfp\_intelx_, a URL da API foi alterada de `2.intelx.io` para `free.intelx.io`, e a varredura foi repetida.

**Segunda tentativa (bem-sucedida).** A varredura retornou 29 elementos, incluindo **27 entradas "Leak Site URL"** contribuídas pelo `sfp_intelx`.

Resultados da varredura de API no SpiderFoot

#### 4.5 Análise dos resultados

* **Qual módulo contribuiu para a tabela de vazamentos?** `sfp_intelx` (IntelligenceX).
* **O que se vê ao abrir as entradas?** O conteúdo original indexado. No caso do `h4cker.org`, as entradas abriram páginas do próprio site (por exemplo, uma página de curso). Em um alvo real, o mesmo tipo de entrada poderia expor credenciais, documentos internos ou pastes.

**Obs**: Os links de fontes de vazamento e pastes foram abertos somente dentro da VM Kali isolada, pois essas páginas podem ser maliciosas ou conter dados pessoais de terceiros.

***

### 5. Parte 3 – Recon-ng

O Recon-ng é um framework modular no estilo do Metasploit. Cada módulo é um script Python com suas próprias opções, e os resultados são armazenados em um banco de dados por workspace.

#### 5.1 Workspaces

bash

```bash
recon-ng
workspaces help
workspaces list
workspaces create test
back
```

| Tarefa                         | Comando                    |
| ------------------------------ | -------------------------- |
| Listar workspaces              | `workspaces list`          |
| Remover um workspace           | `workspaces remove <nome>` |
| Sair de um workspace ou módulo | `back`                     |

**Obs**: Executar `back` no prompt principal do Recon-ng encerra o framework. Comandos como `modules` e `marketplace` só existem dentro do Recon-ng, e digitá-los no shell comum retorna "command not found".&#x20;

#### 5.2 Módulos e marketplace

No primeiro uso, o Recon-ng (v5.1.2) informa `No modules enabled/installed`, ou seja, nenhum módulo está disponível até que sejam instalados pelo marketplace.

bash

```bash
modules search
marketplace help
marketplace search
marketplace search shodan
marketplace search bing
```

Achados na tabela do marketplace (colunas **D** = possui dependências, **K** = exige chaves):

* Os cinco módulos do **Shodan** têm **D** e **K**: exigem dependências e uma chave de API.
* Entre os módulos do **Bing**, apenas `recon/domains-hosts/bing_domain_web` não tem nenhum dos dois requisitos.

#### 5.3 Instalando módulos

bash

```bash
marketplace info recon/domains-hosts/bing_domain_web
marketplace install recon/domains-hosts/bing_domain_web
marketplace install recon/domains-hosts/hackertarget
modules search
```

#### 5.4 Executando o HackerTarget

bash

```bash
workspaces create lab1
modules load hackertarget
info
options set SOURCE hackxor.net
run
dashboard
show hosts
```

* O módulo tem uma única opção: **SOURCE**.
* Os resultados ficam na tabela **hosts**. Foram descobertos **9 hosts**.

| Host                     | Endereço IP    |
| ------------------------ | -------------- |
| analytics.hackxor.net    | 138.68.117.124 |
| dreaded.hackxor.net      | 138.68.117.124 |
| hkrb.hackxor.net         | 138.68.117.124 |
| hmrc.hackxor.net         | 138.68.117.124 |
| intranet.hackxor.net     | 10.60.10.18    |
| phonecorp.hackxor.net    | 138.68.117.124 |
| research1.hackxor.net    | 138.68.117.124 |
| transparency.hackxor.net | 138.68.117.124 |
| transperncy.hackxor.net  | 138.68.117.124 |

Tabela de hosts do Recon-ng

**Obs:** o host `intranet.hackxor.net` resolve para **10.60.10.18**, um endereço privado (RFC 1918) publicado no DNS público. Isso é uma exposição de informação: revela a existência de uma rede interna e seu esquema de endereçamento.

#### 5.5 Comparação com o módulo Bing

Em um workspace separado, o `bing_domain_web` foi executado contra o mesmo alvo e retornou **0 hosts**, contra 9 do HackerTarget.

A URL montada pelo módulo usava o operador de busca legado `domain:`, que o Bing não suporta mais. O módulo (atualizado pela última vez em 2019) depende de scraping de um buscador, enquanto o HackerTarget consulta uma API dedicada de dados DNS. A lição é que fontes diferentes retornam resultados diferentes e que módulos antigos podem falhar silenciosamente, por isso é importante combinar e validar os resultados.

#### 5.6 Recon-web

bash

```bash
recon-web
```

A interface é servida em `http://127.0.0.1:5000` (o prefixo `http://` completo é necessário no navegador). Ela abre no workspace `default`, que está vazio. Ao selecionar outro workspace pelo nome no cabeçalho da página, as tabelas aparecem, e os resultados podem ser exportados (por exemplo, em XLSX).

Interface do Recon-web

### 6. Parte 4 – Arquivos interessantes

O módulo `discovery/info_disclosure/interesting_files` não exige dependências nem chaves de API.

bash

```bash
marketplace install discovery/info_disclosure/interesting_files
workspaces create lab3
modules load interesting_files
options set SOURCE hackxor.net
run
```

O módulo testou 11 caminhos comuns. Apenas um retornou HTTP 200:

| Caminho                                                     | Resultado        |
| ----------------------------------------------------------- | ---------------- |
| `/robots.txt`                                               | 200 – encontrado |
| `/sitemap.xml`, `/sitemap.xml.gz`, `/crossdomain.xml`       | 404              |
| `/phpinfo.php`, `/test.php`, `/elmah.axd`, `/server-status` | 404              |
| `/jmx-console/`, `/admin-console/`, `/web-console/`         | 404              |

O arquivo foi salvo no diretório do workspace (`~/.recon-ng/workspaces/lab3/`), e não como CSV:

bash

```bash
cat ~/.recon-ng/workspaces/lab3/http_hackxor.net_robots.txt
```

text

```
User-agent: *
Disallow: /settings
Disallow: /pleasebanme
```

O `robots.txt` não é um controle de acesso. Ele apenas pede que os rastreadores não indexem certos caminhos, e por isso acaba listando locais que o responsável considera sensíveis, o que o torna um bom ponto de partida para enumeração adicional.

***

### 7. Perguntas de reflexão

**1. Qual sua opinião sobre o recurso de workspaces do Recon-ng e como você o utilizaria?**

> Os workspaces isolam cada investigação com seu próprio banco de dados e configurações, evitando que os resultados se misturem. Podem ser organizados por cliente, por alvo ou por fase de um engajamento. Neste laboratório, foram usados workspaces separados para a execução do HackerTarget, a comparação com o Bing e a busca por arquivos interessantes, e cada um pôde ser consultado depois de forma independente.

**2. A arquitetura modular facilita o uso do Recon-ng?**

> Sim. Todos os módulos seguem o mesmo fluxo (`info`, `options set`, `run`, `show`), então não é preciso memorizar argumentos diferentes para cada ferramenta. Apenas a opção `SOURCE` muda, e todos os resultados são armazenados em um único banco, o que facilita a comparação entre fontes de dados.

***

### 8. Principais aprendizados

* O reconhecimento passivo pode revelar muita informação sem tocar no alvo.
* Planos gratuitos de API são limitados, e a análise dos logs é essencial para entender por que um módulo retorna pouco ou nenhum dado.
* Registros DNS públicos e o `robots.txt` podem expor detalhes internos, como endereços IP privados e caminhos sensíveis.
* Módulos baseados em motores de busca ficam obsoletos rapidamente, então é recomendável correlacionar resultados de várias fontes.

#### Recomendações defensivas

* Evitar publicar hostnames internos e endereços IP privados no DNS público.
* Não depender do `robots.txt` para esconder caminhos sensíveis; protegê-los com autenticação.
* Monitorar fontes de vazamento e pastes em busca de domínios e credenciais da organização.
* Remover subdomínios sem uso e manter os registros DNS atualizados.
