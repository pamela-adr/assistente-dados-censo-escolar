\## Índice de Evidências



Este diretório reúne os arquivos utilizados para demonstrar e documentar o desenvolvimento, os testes e a avaliação do Assistente de Dados Educacionais do Brasil.



\## Vídeos de demonstração

Os vídeos de demonstração do projeto estão disponíveis no Google Drive:

[ Acessar pasta com os vídeos](https://drive.google.com/drive/folders/11el6-ENkzEThjx-stULTM31b5OD69mnY?usp=sharing)

- `primeira.demonstração_em audio.mp4` — gravação com narração sobre o projeto.
- `segunda_demonstração_tela_streamlit.mp4` — demonstração da aplicação em funcionamento no Streamlit.



\## Avaliação do sistema



\- `resultado\_avaliacao.txt` — resultado da avaliação do Qwen 2.5 3B.

\- `resultado\_baseline.json` — resultados individuais da avaliação do baseline.

\- `comparacao\_modelos.json` — comparação entre o modelo com prompt completo e o baseline.

\- `analise\_avaliacao.md` — análise dos resultados obtidos.



\## Avaliação das explicações



\- `avaliacao\_explicacoes.json` — resultados da avaliação das explicações geradas.

\- `avaliacao\_explicacoes.md` — análise da qualidade das explicações.



\## Segurança



\- `catalogo\_testes\_seguranca.md` — catálogo dos testes de segurança realizados.


## Análise de casos de falha

- `casos_de_falha.md` — análise de três exemplos em que as explicações geradas pelo Qwen 2.5 3B não corresponderam ao funcionamento das consultas SQL.

## Integração contínua

- **Status:** execução concluída com sucesso na tag `v1.0`.
- **Fluxo:** Testes automatizados — GitHub Actions.
- **Link da execução:** https://github.com/pamela-adr/assistente-dados-censo-escolar/actions/runs/46179638476
- **Captura:** `integracao_continua.png`.
- **Resultado:** todos os testes da execução foram aprovados.
- **Evidência visual:** captura da execução verde do GitHub Actions.