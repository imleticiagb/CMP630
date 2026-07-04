# A Percepção de Mulheres da Área de TI sobre Sistemas Automatizados de Recrutamento

Este repositório contém a documentação, os dados e os códigos da pesquisa sobre a percepção de profissionais mulheres da área de tecnologia da informação em relação ao uso de sistemas automatizados de recrutamento (Applicant Tracking Systems, ou ATS). O estudo foi conduzido no Instituto de Informática da Universidade Federal do Rio Grande do Sul (UFRGS).

A pesquisa investiga o nível de confiança, a transparência percebida, as principais dificuldades enfrentadas e as percepções de viés algorítmico em plataformas populares de contratação.

## Estrutura do Repositório

### Arquivos na Raiz do Repositório

* A_percepção_de_mulheres_da_área_de_TI_sobre_sistemas_automatizados_de_recrutamento.pdf: Artigo científico completo que descreve a fundamentação teórica, a metodologia da pesquisa, os resultados quantitativos da escala Likert e a discussão qualitativa baseada na perspectiva de Sistemas Colaborativos (CSCW).
* ATS_Mulheres_TI.pptx: Apresentação em formato de slides que resume os objetivos da pesquisa, as questões investigadas, o perfil das 35 participantes da pesquisa, os resultados estatísticos detalhados e as conclusões do trabalho.
* analise_tematica_ATS.pdf: Relatório qualitativo detalhado que registra o processo de análise temática realizado com base no método de Braun e Clarke (2006). Contém a familiarização, a codificação inicial e o detalhamento dos temas qualitativos identificados.
* respostas_forms.pdf: Arquivo contendo o registro visual completo das respostas obtidas por meio do formulário do Google Forms utilizado para a coleta de dados.
* README.md: Este arquivo com a descrição geral do projeto e de sua estrutura.

### Pasta notebook

Esta pasta contém o código utilizado para o processamento e a análise estatística dos dados, além das bases de dados em formato CSV e das imagens geradas na análise.

* analise_likert.ipynb: Jupyter Notebook contendo os códigos em Python para importação dos dados brutos, limpeza, cálculo de médias e medianas das perguntas Likert, cálculo da matriz de correlação de Spearman, análises por área de atuação e senioridade, e geração dos gráficos.
* dados_likert_processados.csv: Tabela em formato CSV que armazena os dados processados e convertidos para valores numéricos referentes às 14 afirmações de escala Likert.
* estatisticas_likert.csv: Tabela em formato CSV que apresenta as estatísticas descritivas (média, mediana, desvio padrão, mínimo e máximo) calculadas para cada afirmação do questionário.
* matriz_correlacao_spearman.csv: Matriz de correlação de Spearman em formato CSV contendo os coeficientes de associação calculados entre as diferentes perguntas da escala Likert.
* respostas_forms_planilha.csv: Planilha com os dados originais coletados do formulário contendo 35 registros e 24 colunas de respostas demográficas e de escala de percepção.
* Gráficos gerados (arquivos PNG):
  * dispersao_perguntas_chave.png: Gráfico de dispersão focado na correlação de pares específicos de perguntas de alta relevância.
  * distribuicao_respostas.png: Painel de histogramas exibindo a distribuição de frequência de respostas de 1 a 5 para cada uma das afirmações.
  * matriz_correlacao_spearman.png: Heatmap de correlação de Spearman mostrando a intensidade das relações positivas e negativas entre as variáveis.
  * medias_likert.png: Gráfico de barras horizontais apresentando a média de concordância geral de cada pergunta.
  * medias_por_area.png: Gráfico comparativo de médias de concordância separadas por grandes áreas de atuação das participantes.
  * medias_por_senioridade.png: Gráfico comparativo exibindo o nível de concordância média conforme as faixas de senioridade das respondentes.

## Principais Resultados e Conclusões da Pesquisa

Com base nos dados numéricos e nos relatos textuais de 35 participantes, foram consolidadas as seguintes conclusões:

### Resultados Quantitativos

* Transparência: 94,3% das participantes indicaram que consideram os processos automatizados não transparentes. A média de transparência percebida foi de apenas 1,37 em uma escala de 1 a 5.
* Entendimento de critérios: 60% declararam não compreender os critérios que os sistemas ATS utilizam para classificar os candidatos.
* Retorno de processos: 91,4% relataram dificuldade em entender o motivo de suas eliminações, e 82,8% afirmaram que já foram rejeitadas por processos seletivos automatizados sem entender a justificativa técnica.
* Vieses e preconceitos: 82,8% acreditam que sistemas ATS podem apresentar algum tipo de viés, e 88,6% concordam que esses sistemas podem reproduzir preconceitos existentes na sociedade brasileira. Apenas 1,77 foi a nota média dada para a confiança na capacidade de o ATS avaliar candidatos com justiça.
* Foco em palavras-chave: 94,3% das participantes concordam que as plataformas ATS priorizam palavras-chave em detrimento de habilidades reais e experiências substantivas.
* Desumanização: 94,3% relataram sentir que os processos seletivos baseados em inteligência artificial são desumanizados.
* Preferências e demandas: 91,5% preferem processos seletivos conduzidos por recrutadores humanos. Além disso, 94,3% concordam fortemente que as plataformas ATS deveriam explicar com clareza os motivos de rejeição.

### Resultados Qualitativos (Temas da Análise Temática)

A análise das 59 respostas qualitativas estruturou-se em quatro temas centrais e um subtema transversal:

1. Falta de Transparência: Caracterizada pela ausência de justificativas adequadas após rejeições imediatas e pelo envio frequente de mensagens padrão pré-configuradas.
2. Desumanização do Processo: Sentimento gerado por dinâmicas e testes gravados em vídeo avaliados exclusivamente por algoritmos, sem contato humano direto.
3. Percepção de Viés e Injustiça: Relatos de eliminação instantânea de candidatas altamente qualificadas devido a pequenos desajustes de vocabulário ou de formato em relação às palavras-chave configuradas pelas empresas.
4. Problemas Técnicos e Operacionais: Registro de erros, falhas de conexão ou travamentos de plataformas em etapas de provas que acabaram culminando em eliminação sem canal direto para recurso.
* Subtema Transversal (Demanda por Revisão Humana): Necessidade manifestada pelas participantes de haver supervisão humana em etapas decisórias dos processos seletivos.

## Como Executar as Análises

Para reproduzir a análise estatística dos dados, certifique-se de ter instalado os pacotes listados a seguir:

* pandas
* numpy
* matplotlib
* seaborn
* ipykernel

Com o ambiente de Python configurado, você pode abrir e rodar o arquivo analise_likert.ipynb localizado no diretório notebook para gerar novamente as tabelas de estatísticas e os gráficos salvos na pasta.
