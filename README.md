# Demanda por bicicletas compartilhadas em Seul

**Disciplina:** Análise de Dados e Boas Práticas  
**Aluna:** Alanis Paes · matrícula 4052026000074  
**Versão:** 1.2

O projeto analisa as locações por hora do sistema de bicicletas compartilhadas de Seul. As duas perguntas são: como o uso difere entre horas com e sem chuva e como o perfil horário muda entre segunda a sexta e sábado/domingo?

O notebook reúne a verificação de qualidade, as estatísticas, três gráficos e a preparação dos dados. A análise é descritiva e não inclui treinamento de modelos.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `MVP_Seoul_Bike_Sharing.ipynb` | Código, resultados e explicações da análise |
| `SeoulBikeData.csv` | Dados originais, sem alterações |
| `DATASET.md` | Fonte, licença e identificação do CSV |
| `requirements.txt` | Versões das bibliotecas usadas no notebook |

## Executar no Google Colab

1. Acesse o [Google Colab](https://colab.research.google.com/).
2. Em **Arquivo > Fazer upload de notebook**, selecione `MVP_Seoul_Bike_Sharing.ipynb` deste projeto.
3. Use um ambiente Python com CPU e execute todas as células em ordem.
4. Confira os três gráficos e a Tabela 11, na seção 5.5.

Quando o CSV não está na pasta de execução, o notebook baixa o ZIP da UCI e lê o CSV contido nele. Também é possível enviar `SeoulBikeData.csv` pelo painel de arquivos do Colab. O conteúdo é conferido por SHA-256 antes da leitura.

## Executar no computador

Extraia o ZIP e abra um terminal na pasta do projeto. Com Python 3.12:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab MVP_Seoul_Bike_Sharing.ipynb
```

No Windows, use `.venv\Scripts\activate` para ativar o ambiente. No JupyterLab, selecione o kernel desse ambiente e execute as células em ordem. A instalação das bibliotecas exige internet; com o CSV na pasta, a análise funciona sem conexão.

As tabelas `dados_origem`, `dados_preparados` e `dados_operacionais` ficam disponíveis na memória após a execução. O CSV original permanece intacto.

## Validação

As 14 células de código foram executadas em ordem, em um kernel Jupyter com Python 3.12.11 e as versões de `requirements.txt`. As tabelas e os três gráficos estão salvos no notebook. Foram conferidos os resultados da análise, a leitura local, a leitura do ZIP obtido da UCI e a rejeição de um CSV alterado. A execução não foi feita em um ambiente real do Colab.

## Endereços do projeto

- [Repositório no GitHub](https://github.com/alanispaes/mvp-alanispaes-anldados-e-bp)
- [Abrir a versão publicada no Colab](https://colab.research.google.com/github/alanispaes/mvp-alanispaes-anldados-e-bp/blob/main/MVP_Seoul_Bike_Sharing.ipynb)
- [Dados na fonte original (UCI)](https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand)

Para usar esta revisão, envie o notebook deste ZIP ao Colab ou atualize os arquivos no repositório. Os endereços do GitHub e do Colab acima são os informados no projeto e dependem da publicação e das permissões do repositório. O carregamento dos dados usa a UCI e funciona independentemente desses links. Antes da entrega, confira o acesso aos links e as regras da disciplina sobre a escolha da base. Se houver exigência de edição compartilhada, salve uma cópia no Google Drive e configure as permissões solicitadas.

## Fonte dos dados

Easwaramoorthy, S. (2020). *Seoul Bike Sharing Demand* [Dataset]. UCI Machine Learning Repository. [DOI 10.24432/C5F62R](https://doi.org/10.24432/C5F62R). Licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Os detalhes estão em `DATASET.md`.
