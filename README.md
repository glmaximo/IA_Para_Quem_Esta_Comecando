# IA para quem está começando

Curso prático de inteligência artificial para profissionais de escritório de qualquer área. Em 30 aulas, você vai do primeiro prompt a um projeto completo, com **dados oficiais do Banco Central**, **Google Gemini**, **Google Colab**, **Excel com Copilot**, **Power Query**, **Claude** e outras ferramentas de IA, sempre com segurança e conferência.

> **A IA sugere. Você confere e assina.**

---

## Para quem é

- Profissionais de áreas como administração, finanças, RH, saúde, jurídico, educação e indústria
- Quem nunca programou e quer usar IA no trabalho com método
- Quem já usa IA, mas quer resultados confiáveis, conferidos e reproduzíveis

Não é preciso saber programar: o código é gerado com o Gemini, e você aprende a ler e conferir cada etapa.

---

## O que você vai aprender

- Entender o que é IA, modelo, LLM e prompt, e como o Google Gemini se encaixa nisso
- Escrever prompts claros, com papel, contexto, tarefa, formato e limites
- Encontrar dados oficiais no Banco Central e baixá-los com Python, sem instalar nada
- Salvar e organizar os arquivos no Google Drive e levar os dados para o Excel
- Tratar, organizar e criar gráficos com o Copilot
- Automatizar a limpeza e a atualização de dados com o Power Query
- Produzir relatórios, documentos, apresentações, áudios e sites com IA
- Pesquisar com fontes e evitar informação falsa
- Proteger dados pessoais e sigilosos (LGPD) em todas as etapas

---

## Estudo de caso do curso

Ao longo dos módulos 2 e 3, a turma trabalha com uma pergunta real:

**Quando os juros e a inflação sobem, a inadimplência das famílias acompanha?**

| Série | Código SGS | Unidade | Periodicidade |
|---|---|---|---|
| Inadimplência da carteira de crédito, pessoas físicas, total | 21084 | % da carteira | Mensal |
| Taxa média de juros das operações de crédito, pessoas físicas, total | 20716 | % ao ano | Mensal |
| IPCA, variação mensal | 433 | % ao mês | Mensal |

Fonte: Banco Central do Brasil, Sistema Gerenciador de Séries Temporais (SGS).

---

## Conteúdo do curso

### Módulo 1 · Começando pelo Google Gemini
| Aula | Título |
|---|---|
| 01 | O que é IA e o que é o Google Gemini |
| 02 | A origem do Gemini: da DeepMind aos dias de hoje |
| 03 | Planos do Gemini: qual escolher para o seu trabalho |
| 04 | Como pedir à IA e receber o que você precisa |

### Módulo 2 · Dados oficiais com o ecossistema Google
| Aula | Título |
|---|---|
| 05 | Encontrando os dados no Banco Central: inadimplência, juros e IPCA |
| 06 | Gerando o código Python com o Gemini |
| 07 | Rodando o código no Google Colab |
| 08 | Salvando os resultados no Google Drive |
| 09 | Baixando as planilhas em Excel |

### Módulo 3 · Excel com Copilot
| Aula | Título |
|---|---|
| 10 | Tratando a planilha com o Copilot |
| 11 | Organizando as três séries em uma base única |
| 12 | Gráficos com o Copilot |
| 13 | Copilot no Excel: do pedido em texto à planilha pronta |

### Módulo 4 · Power Query e atualização automática
| Aula | Título |
|---|---|
| 14 | Power Query sem medo: limpe uma planilha bagunçada |
| 15 | Do arquivo bruto à tabela pronta com IA |
| 16 | Juntar planilhas e descobrir o que os números escondem |
| 17 | Junte arquivos de uma pasta e atualize com um clique |
| 18 | Deixe a IA fazer as tarefas repetitivas por você |

### Módulo 5 · Claude para relatórios e documentos
| Aula | Título |
|---|---|
| 19 | Relatórios profissionais com o Claude |
| 20 | Documentos, pareceres e laudos com IA, sem riscos |
| 21 | Um assistente que conhece o seu trabalho: Projetos no Claude |

### Módulo 6 · Conteúdo com IA: slides, áudio e sites
| Aula | Título |
|---|---|
| 22 | Apresentações completas no Gamma |
| 23 | Podcasts e áudios com o ElevenLabs |
| 24 | Seu site e portfólio no Lovable |

### Módulo 7 · Pesquisa avançada e IA no dia a dia
| Aula | Título |
|---|---|
| 25 | Pesquisar com IA sem cair em informação falsa |
| 26 | Pesquisa avançada com Perplexity e DeepSeek |
| 27 | Análise de dados simples no ChatGPT |
| 28 | Imagens para o trabalho com o Gemini |
| 29 | Caixa de entrada sob controle com o Gemini |

### Módulo 8 · Projeto final
| Aula | Título |
|---|---|
| 30 | Projeto final: do e-mail ao portfólio publicado |

---

## Ferramentas utilizadas

| Ferramenta | Uso no curso | Custo para praticar |
|---|---|---|
| Google Gemini | Conceitos, prompts, pesquisa, código, imagens e e-mail | Versão sem custo |
| Google Colab | Rodar o código Python no navegador | Sem custo |
| Google Drive | Guardar dados e notebooks | Sem custo (15 GB) |
| Microsoft Excel + Copilot | Tratamento, organização e gráficos | Requer Microsoft 365 com Copilot |
| Power Query | Limpeza e atualização automática | Incluído no Excel |
| Claude | Relatórios, documentos e Projetos | Versão sem custo |
| Gamma | Apresentações | Plano gratuito |
| ElevenLabs | Áudio e narração | Plano gratuito |
| Lovable | Site e portfólio | Plano gratuito |
| Perplexity e DeepSeek | Pesquisa com fontes | Versões sem custo |
| ChatGPT | Análise de dados simples | Versão sem custo |

Planos, limites e preços mudam com frequência. Confira sempre a página oficial de cada ferramenta.

---

## Exemplo: baixando as três séries no Google Colab

```python
import pandas as pd
import requests

SERIES = {"inadimplencia_pf": 21084, "juros_pf": 20716, "ipca": 433}
INICIO = "01/01/2019"                              # a API aceita até 10 anos por consulta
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

O passo a passo completo, com salvamento no Drive e exportação para Excel, está nos materiais das Aulas 06 a 09.

---

## Estrutura do repositório

```
IA_Para_Quem_Esta_Comecando/
├── README.md
├── materiais/          # Materiais de apoio em PDF (uma aula por arquivo) e e-book
├── notebooks/          # Notebooks do Google Colab (Aulas 06 a 09)
├── dados/              # Arquivos de exemplo (CSV e XLSX)
├── power-query/        # Códigos M das Aulas 14 a 18
└── prompts/            # Banco de prompts do curso
```

---

## Como usar os materiais

1. **Antes da aula:** leia os conceitos e os cuidados de cada seção do material de apoio.
2. **Durante a aula:** copie os prompts e troque o que está entre colchetes pelo seu caso.
3. **Depois da aula:** faça o "Mão na massa" e confira números e fontes antes de usar no trabalho.

---

## Regras de ouro

- **Proteja dados:** não cole dados pessoais ou sigilosos (CPF, salário, saúde, contratos) em ferramentas de IA. A LGPD vale para a IA.
- **Use a conta certa:** dado da empresa só na conta corporativa.
- **Confira:** números, nomes e fontes. A IA pode errar com confiança.
- **Declare o uso de IA:** quem assina responde pelo resultado.

---

## Autor

**Prof. George Lucas Máximo Ferreira**
Economista, cientista de dados e professor. Mestre em Teoria Econômica (UEM), doutorando em Teoria Econômica (UEM) e MBA em Data Science e Analytics (USP/Esalq).

- GitHub: [@glmaximo](https://github.com/glmaximo)
- Currículo Lattes: [lattes.cnpq.br/7384837321788311](http://lattes.cnpq.br/7384837321788311)

---

## Licença e uso

© Prof. George Lucas Máximo Ferreira. Todos os direitos reservados.
Os materiais podem ser usados para estudo pessoal. Reprodução, redistribuição ou uso comercial dependem de autorização do autor.

Os dados do Banco Central são públicos e distribuídos sob a licença Open Data Commons Open Database License (ODbL).
