# IA para quem está começando

<p align="justify">Curso prático de inteligência artificial para profissionais de escritório de qualquer área. Em <b>23 videoaulas, 8 módulos e cerca de 7h20 de conteúdo</b>, você vai do primeiro prompt a um projeto final publicado, com <b>dados oficiais do Banco Central</b>, <b>Google Gemini</b>, <b>Excel com Copilot</b>, <b>Power Query</b>, <b>Claude</b>, <b>ChatGPT</b> e outras ferramentas de IA, sempre com segurança e conferência.</p>

> **A IA sugere. Você confere e assina.**

**Acesso rápido:** [Aulas](#conteúdo-do-curso) · [E-book](e-Book) · [Materiais em PDF](Material_de_Apoio) · [Banco de prompts](Banco_de_Prompts) · [Bases de dados](Base_de_Dados_Aula) · [Jogos e apps](Jogos_e_Apps) · [🎮 Jogar Vetor Zero III](https://glmaximo.github.io/Vetor-zero/)

---

## Para quem é

<div align="justify">

- Profissionais de áreas como administração, finanças, RH, saúde, jurídico, educação, indústria e comercial.
- Quem nunca programou e quer usar IA no trabalho com método.
- Quem já usa IA, mas quer resultados confiáveis, conferidos e reproduzíveis.

</div>

<p align="justify">Não é preciso saber programar: o código é gerado com o Gemini, e você aprende a ler e conferir cada etapa.</p>

---

## O que você vai aprender

<div align="justify">

- Entender o que é IA, modelo, LLM e prompt, e escrever pedidos claros, com papel, contexto, tarefa, formato e limites.
- Encontrar dados oficiais no Banco Central e baixá-los com Python no Google Colab, sem instalar nada.
- Tratar planilhas e criar gráficos conversando com o Copilot no Excel.
- Limpar, juntar e atualizar dados automaticamente com o Power Query, com o Claude explicando cada etapa.
- Produzir relatórios, documentos, apresentações, áudios e sites com IA.
- Pesquisar com fontes e evitar informação falsa.
- Usar o ChatGPT para analisar dados, montar dashboards e conectar aplicativos como Gmail e Booking.
- Criar jogos, quizzes, simuladores e aplicativos que rodam no navegador.
- Proteger dados pessoais e sigilosos (LGPD) em todas as etapas.

</div>

---

## Estudo de caso do curso

<p align="justify">Na Aula 3 e no Módulo 3, a turma trabalha com uma pergunta real: <b>quando os juros e a inflação sobem, a inadimplência das famílias acompanha?</b></p>

<table width="100%">
<thead><tr><th align="left" width="34%">Série</th><th align="left" width="13%">Código SGS</th><th align="left" width="25%">Período do arquivo</th><th align="left" width="28%">Pasta no repositório</th></tr></thead>
<tbody>
<tr><td align="left">Inadimplência da carteira de crédito, pessoas físicas</td><td align="left">21084</td><td align="left">Mensal, mar/2011 a out/2026</td><td align="left"><a href="Datasets/Inadimpl%C3%AAnciaPF"><code>Datasets/InadimplênciaPF</code></a></td></tr>
<tr><td align="left">Taxa de juros Selic</td><td align="left">11</td><td align="left">Diária, jan a dez/2023</td><td align="left"><a href="Datasets/Taxa_de_Juros_SELIC"><code>Datasets/Taxa_de_Juros_SELIC</code></a></td></tr>
<tr><td align="left">IPCA, preços monitorados</td><td align="left">4449</td><td align="left">Mensal, jan/1991 a nov/2026</td><td align="left"><a href="Datasets/IPCA"><code>Datasets/IPCA</code></a></td></tr>
</tbody>
</table>

<p align="justify">Fonte: Banco Central do Brasil, Sistema Gerenciador de Séries Temporais (SGS). A série 4449 mede só os preços monitorados, como energia elétrica e gasolina. Para o IPCA cheio, use o código 433.</p>

---

## Conteúdo do curso

> **Atenção à numeração dos PDFs.** Os materiais de apoio e o e-book foram escritos em 30 partes, e as videoaulas reúnem esse conteúdo em 23. Use a coluna **Material (PDF)** para abrir o arquivo certo de cada aula.

### Módulo 1 · Começando pelo Google Gemini

<table width="100%">
<thead><tr><th align="left" width="8%">Aula</th><th align="left" width="37%">Título</th><th align="left" width="37%">O que você faz</th><th align="left" width="18%">Material (PDF)</th></tr></thead>
<tbody>
<tr><td align="left">01</td><td align="left">O que é IA e o que é o Google Gemini</td><td align="left">Conceitos essenciais, o lugar do Gemini entre as IAs e as regras de ouro desde o primeiro dia</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_01_O_que_e_IA_e_o_que_e_o_Google_Gemini.pdf">01</a> · <a href="Material_de_Apoio/Material_de_Apoio_Aula_02_A_origem_do_Gemini_da_DeepMind_aos_dias_de_hoje.pdf">02</a> · <a href="Material_de_Apoio/Material_de_Apoio_Aula_03_Planos_do_Gemini_qual_escolher_para_o_seu_trabalho.pdf">03</a></td></tr>
<tr><td align="left">02</td><td align="left">Como pedir à IA e receber o que você precisa</td><td align="left">Estrutura, exemplos e iteração para respostas que você realmente usa</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_04_Como_pedir_a_IA_e_receber_o_que_voce_precisa.pdf">04</a></td></tr>
</tbody>
</table>

### Módulo 2 · Dados oficiais com o ecossistema Google

<table width="100%">
<thead><tr><th align="left" width="8%">Aula</th><th align="left" width="37%">Título</th><th align="left" width="37%">O que você faz</th><th align="left" width="18%">Material (PDF)</th></tr></thead>
<tbody>
<tr><td align="left">03</td><td align="left">Encontrando os dados no Banco Central: inadimplência, juros e IPCA</td><td align="left">O SGS do BCB, código gerado no Gemini, Google Colab, Drive e download em Excel</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_05_Encontrando_os_dados_no_Banco_Central_inadimplencia_juros_e_IPCA.pdf">05</a> · <a href="Material_de_Apoio/Material_de_Apoio_Aula_06_Gerando_o_codigo_Python_com_o_Gemini.pdf">06</a> · <a href="Material_de_Apoio/Material_de_Apoio_Aula_07_Rodando_o_codigo_no_Google_Colab.pdf">07</a> · <a href="Material_de_Apoio/Material_de_Apoio_Aula_08_Salvando_os_resultados_no_Google_Drive.pdf">08</a> · <a href="Material_de_Apoio/Material_de_Apoio_Aula_09_Baixando_as_planilhas_em_Excel.pdf">09</a></td></tr>
</tbody>
</table>

### Módulo 3 · Excel com Copilot

<table width="100%">
<thead><tr><th align="left" width="8%">Aula</th><th align="left" width="37%">Título</th><th align="left" width="37%">O que você faz</th><th align="left" width="18%">Material (PDF)</th></tr></thead>
<tbody>
<tr><td align="left">04</td><td align="left">Tratando a planilha com o Copilot</td><td align="left">Preparar a base, renomear, converter e criar colunas conversando com o Excel</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_10_Tratando_a_planilha_com_o_Copilot.pdf">10</a> · <a href="Material_de_Apoio/Material_de_Apoio_Aula_11_Organizando_as_tres_series_em_uma_base_unica.pdf">11</a></td></tr>
<tr><td align="left">05</td><td align="left">Gráficos com o Copilot</td><td align="left">Inadimplência, juros e inflação em visuais claros, honestos e prontos para o relatório</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_12_Graficos_com_o_Copilot.pdf">12</a></td></tr>
<tr><td align="left">06</td><td align="left">Copilot no Excel: do pedido em texto à planilha pronta</td><td align="left">Copilot em modo agente, função COPILOT e fórmulas explicadas</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_13_Copilot_no_Excel_do_pedido_em_texto_a_planilha_pronta.pdf">13</a></td></tr>
</tbody>
</table>

### Módulo 4 · Power Query e atualização automática

<table width="100%">
<thead><tr><th align="left" width="8%">Aula</th><th align="left" width="37%">Título</th><th align="left" width="37%">O que você faz</th><th align="left" width="18%">Material (PDF)</th></tr></thead>
<tbody>
<tr><td align="left">07</td><td align="left">Power Query sem medo: limpe uma planilha bagunçada</td><td align="left">Do relatório exportado do sistema à tabela pronta, com o Claude explicando cada etapa</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_14_Power_Query_sem_medo_limpe_uma_planilha_baguncada.pdf">14</a></td></tr>
</tbody>
</table>

### Módulo 5 · Claude para dados, relatórios e documentos

<table width="100%">
<thead><tr><th align="left" width="8%">Aula</th><th align="left" width="37%">Título</th><th align="left" width="37%">O que você faz</th><th align="left" width="18%">Material (PDF)</th></tr></thead>
<tbody>
<tr><td align="left">08</td><td align="left">Do arquivo bruto à tabela pronta com o Claude</td><td align="left">O Claude escreve e explica o código M do Power Query, passo a passo</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_15_Do_arquivo_bruto_a_tabela_pronta_com_IA.pdf">15</a></td></tr>
<tr><td align="left">09</td><td align="left">Juntar planilhas com o Claude e descobrir o que os números escondem</td><td align="left">Fórmulas e tabela dinâmica com o Claude: o Pix por habitante</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_16_Juntar_planilhas_e_descobrir_o_que_os_numeros_escondem.pdf">16</a></td></tr>
<tr><td align="left">10</td><td align="left">Junte arquivos de uma pasta com o Claude e atualize com um clique</td><td align="left">Combinar pasta, mesclar consultas e atualizar tudo, com o Claude orientando</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_17_Junte_arquivos_de_uma_pasta_e_atualize_com_um_clique.pdf">17</a></td></tr>
<tr><td align="left">11</td><td align="left">Tarefas repetitivas no automático com o Claude</td><td align="left">Power Query ligado à API e planilha que se atualiza sozinha, com o Claude</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_18_Deixe_a_IA_fazer_as_tarefas_repetitivas_por_voce.pdf">18</a></td></tr>
<tr><td align="left">12</td><td align="left">Relatórios profissionais com o Claude</td><td align="left">Do arquivo de dados ao documento revisado, com fontes e hipóteses</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_19_Relatorios_profissionais_com_o_Claude.pdf">19</a></td></tr>
<tr><td align="left">13</td><td align="left">Documentos, pareceres e laudos com IA, sem riscos</td><td align="left">Modelos, NotebookLM e Copilot no Word, com responsabilidade técnica</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_20_Documentos_pareceres_e_laudos_com_IA_sem_riscos.pdf">20</a></td></tr>
<tr><td align="left">14</td><td align="left">Um assistente que conhece o seu trabalho: Projetos no Claude</td><td align="left">Instruções, arquivos de referência e padrões que se repetem</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_21_Um_assistente_que_conhece_o_seu_trabalho_Projetos_no_Claude.pdf">21</a></td></tr>
</tbody>
</table>

### Módulo 6 · Conteúdo com IA: slides, áudio e sites

<table width="100%">
<thead><tr><th align="left" width="8%">Aula</th><th align="left" width="37%">Título</th><th align="left" width="37%">O que você faz</th><th align="left" width="18%">Material (PDF)</th></tr></thead>
<tbody>
<tr><td align="left">15</td><td align="left">Apresentações completas no Gamma</td><td align="left">Do roteiro ao deck com a sua identidade visual</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_22_Apresentacoes_completas_no_Gamma.pdf">22</a></td></tr>
<tr><td align="left">16</td><td align="left">Podcasts e áudios com o ElevenLabs</td><td align="left">Do texto ao episódio com duas vozes, sem gravar nada</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_23_Podcasts_e_audios_com_o_ElevenLabs.pdf">23</a></td></tr>
<tr><td align="left">17</td><td align="left">Seu site e portfólio no Lovable</td><td align="left">Uma página profissional criada por conversa, publicada em minutos</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_24_Seu_site_e_portfolio_no_Lovable.pdf">24</a></td></tr>
</tbody>
</table>

### Módulo 7 · Pesquisa avançada e IA no dia a dia

<table width="100%">
<thead><tr><th align="left" width="8%">Aula</th><th align="left" width="37%">Título</th><th align="left" width="37%">O que você faz</th><th align="left" width="18%">Material (PDF)</th></tr></thead>
<tbody>
<tr><td align="left">18</td><td align="left">Pesquisar com IA sem cair em informação falsa</td><td align="left">Perplexity e Grok sem cair em armadilhas</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_25_Pesquisar_com_IA_sem_cair_em_informacao_falsa.pdf">25</a></td></tr>
<tr><td align="left">19</td><td align="left">Pesquisa avançada com Perplexity e DeepSeek</td><td align="left">Pesquisa profunda, comparação de fontes e cuidado com privacidade</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_26_Pesquisa_avancada_com_Perplexity_e_DeepSeek.pdf">26</a></td></tr>
<tr><td align="left">20</td><td align="left">Análise de dados e dashboards no ChatGPT</td><td align="left">Envie a planilha, faça perguntas, monte o painel e confira os números</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_27_Analise_de_dados_simples_no_ChatGPT.pdf">27</a></td></tr>
<tr><td align="left">21</td><td align="left">Conectores do ChatGPT: Gmail e Booking no dia a dia</td><td align="left">E-mails e viagens com o ChatGPT conectado aos seus aplicativos</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_29_Caixa_de_entrada_sob_controle_com_o_Gemini.pdf">29</a></td></tr>
<tr><td align="left">22</td><td align="left">Jogos, quizzes e simuladores: crie artefatos interativos com IA</td><td align="left">Do prompt ao jogo ou aplicativo que roda no navegador</td><td align="left"><a href="Jogos_e_Apps">Jogos e apps</a></td></tr>
</tbody>
</table>

<p align="justify">O PDF da Aula 21 trata do mesmo tema, a caixa de entrada, com o Gemini. Leitura complementar: <a href="Material_de_Apoio/Material_de_Apoio_Aula_28_Imagens_para_o_trabalho_com_o_Gemini.pdf">28 · Imagens para o trabalho com o Gemini</a>.</p>

### Módulo 8 · Projeto final

<table width="100%">
<thead><tr><th align="left" width="8%">Aula</th><th align="left" width="37%">Título</th><th align="left" width="37%">O que você faz</th><th align="left" width="18%">Material (PDF)</th></tr></thead>
<tbody>
<tr><td align="left">23</td><td align="left">Projeto final: sites, painéis e apps criados e publicados com IA</td><td align="left">Integre as ferramentas do curso em uma entrega real</td><td align="left"><a href="Material_de_Apoio/Material_de_Apoio_Aula_30_Projeto_final_do_e_mail_ao_portfolio_publicado.pdf">30</a></td></tr>
</tbody>
</table>

---

## Ferramentas utilizadas

<table width="100%">
<thead><tr><th align="left" width="25%">Ferramenta</th><th align="left" width="15%">Aulas</th><th align="left" width="35%">Uso no curso</th><th align="left" width="25%">Custo para praticar</th></tr></thead>
<tbody>
<tr><td align="left">Google Gemini</td><td align="left">1 a 3</td><td align="left">Conceitos, prompts e geração de código</td><td align="left">Versão sem custo</td></tr>
<tr><td align="left">Google Colab e Drive</td><td align="left">3</td><td align="left">Rodar o código Python e guardar os arquivos</td><td align="left">Sem custo</td></tr>
<tr><td align="left">Excel com Copilot</td><td align="left">4 a 6</td><td align="left">Tratamento, organização e gráficos</td><td align="left">Requer Microsoft 365 com Copilot</td></tr>
<tr><td align="left">Power Query</td><td align="left">7 a 11</td><td align="left">Limpeza e atualização automática</td><td align="left">Incluído no Excel</td></tr>
<tr><td align="left">Claude</td><td align="left">7 a 14</td><td align="left">Código M, relatórios, documentos e Projetos</td><td align="left">Versão sem custo</td></tr>
<tr><td align="left">NotebookLM</td><td align="left">13</td><td align="left">Consulta a documentos com fontes</td><td align="left">Versão sem custo</td></tr>
<tr><td align="left">Gamma</td><td align="left">15</td><td align="left">Apresentações</td><td align="left">Plano gratuito</td></tr>
<tr><td align="left">ElevenLabs</td><td align="left">16</td><td align="left">Podcasts e narração</td><td align="left">Plano gratuito</td></tr>
<tr><td align="left">Lovable</td><td align="left">17</td><td align="left">Site e portfólio</td><td align="left">Plano gratuito</td></tr>
<tr><td align="left">Perplexity, Grok e DeepSeek</td><td align="left">18 e 19</td><td align="left">Pesquisa com fontes</td><td align="left">Versões sem custo</td></tr>
<tr><td align="left">ChatGPT</td><td align="left">20 a 22</td><td align="left">Análise de dados, dashboards, conectores, jogos e apps</td><td align="left">Versão sem custo, com limites</td></tr>
</tbody>
</table>

<p align="justify">Planos, limites e preços mudam com frequência. Confira sempre a página oficial de cada ferramenta.</p>

---

## Exemplo: baixando as três séries no Google Colab

```python
import pandas as pd
import requests

SERIES = {"inadimplencia_pf": 21084, "selic": 11, "ipca_monitorados": 4449}
INICIO = "01/01/2021"                              # a API aceita até 10 anos por consulta
FIM = pd.Timestamp.today().strftime("%d/%m/%Y")

def baixar(codigo):
    url = (f"https://api.bcb.gov.br/dados/serie/bcdata.sgs.{codigo}/dados"
           f"?formato=json&dataInicial={INICIO}&dataFinal={FIM}")
    df = pd.DataFrame(requests.get(url, timeout=60).json())
    df["data"] = pd.to_datetime(df["data"], format="%d/%m/%Y")
    df["valor"] = pd.to_numeric(df["valor"])
    return df

bases = {nome: baixar(cod) for nome, cod in SERIES.items()}
```

<p align="justify">O passo a passo completo, com salvamento no Drive e exportação para Excel, está nos PDFs 05 a 09 da Aula 3 e no manual da pasta <code>Códigos</code>.</p>

---

## Estrutura do repositório

<table width="100%">
<thead><tr><th align="left" width="25%">Pasta</th><th align="left" width="75%">Conteúdo</th></tr></thead>
<tbody>
<tr><td align="left"><a href="Material_de_Apoio"><code>Material_de_Apoio/</code></a></td><td align="left">30 materiais de apoio em PDF e mapa do conteúdo</td></tr>
<tr><td align="left"><a href="e-Book"><code>e-Book/</code></a></td><td align="left">E-book com todos os materiais de apoio em um só PDF</td></tr>
<tr><td align="left"><a href="Banco_de_Prompts"><code>Banco_de_Prompts/</code></a></td><td align="left">Manuais de prompts: Gemini, Copilot no Excel, Claude e Lovable, e ChatGPT (jogos e apps)</td></tr>
<tr><td align="left"><a href="C%C3%B3digos"><code>Códigos/</code></a></td><td align="left">Manual dos códigos Python usados no Google Colab</td></tr>
<tr><td align="left"><a href="Datasets"><code>Datasets/</code></a></td><td align="left">Séries do Banco Central em CSV</td></tr>
<tr><td align="left"><a href="Base_de_Dados_Aula"><code>Base_de_Dados_Aula/</code></a></td><td align="left">Planilhas das aulas, brutas e tratadas, e apresentação do Censo da Educação Superior</td></tr>
<tr><td align="left"><a href="Jogos_e_Apps"><code>Jogos_e_Apps/</code></a></td><td align="left">Jogos e aplicativos em HTML criados com IA, como o PropostaPro, gerador de orçamentos</td></tr>
<tr><td align="left"><a href="Podcasts"><code>Podcasts/</code></a></td><td align="left">Áudio criado com o ElevenLabs</td></tr>
</tbody>
</table>

---

## Como usar os materiais

<table width="100%">
<thead><tr><th align="left" width="25%">Momento</th><th align="left" width="75%">O que fazer</th></tr></thead>
<tbody>
<tr><td align="left">Antes da aula</td><td align="left">Leia os conceitos e os cuidados de cada seção do material de apoio.</td></tr>
<tr><td align="left">Durante a aula</td><td align="left">Copie os prompts e troque o que está entre colchetes pelo seu caso.</td></tr>
<tr><td align="left">Depois da aula</td><td align="left">Faça o “Mão na massa” e confira números e fontes antes de usar no trabalho.</td></tr>
</tbody>
</table>

---

## Regras de ouro

<table width="100%">
<thead><tr><th align="left" width="25%">Regra</th><th align="left" width="75%">Como aplicar</th></tr></thead>
<tbody>
<tr><td align="left">Proteja dados</td><td align="left">Não cole dados pessoais ou sigilosos (CPF, salário, saúde, contratos) em ferramentas de IA. A LGPD vale para a IA.</td></tr>
<tr><td align="left">Use a conta certa</td><td align="left">Dado da empresa só na conta corporativa.</td></tr>
<tr><td align="left">Confira</td><td align="left">Números, nomes e fontes. A IA pode errar com confiança.</td></tr>
<tr><td align="left">Declare o uso de IA</td><td align="left">Quem assina responde pelo resultado.</td></tr>
</tbody>
</table>

---

## Autor

<p align="justify"><b>Prof. George Lucas Máximo Ferreira</b><br>Economista, cientista de dados e professor. Mestre em Teoria Econômica (UEM), doutorando em Teoria Econômica (UEM) e MBA em Data Science e Analytics (USP/Esalq).</p>

<div align="justify">

- GitHub: [@glmaximo](https://github.com/glmaximo)
- Currículo Lattes: [lattes.cnpq.br/7384837321788311](http://lattes.cnpq.br/7384837321788311)

</div>

---

## Licença e uso

<p align="justify">© Prof. George Lucas Máximo Ferreira. Todos os direitos reservados. Os materiais podem ser usados para estudo pessoal. Reprodução, redistribuição ou uso comercial dependem de autorização do autor.</p>

<p align="justify">Os dados do Banco Central são públicos e distribuídos sob a licença Open Data Commons Open Database License (ODbL).</p>
