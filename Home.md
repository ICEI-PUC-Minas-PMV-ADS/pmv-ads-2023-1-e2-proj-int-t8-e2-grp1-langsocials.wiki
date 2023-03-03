Welcome to the pmv-ads-2023-1-e2-proj-int-t8-e2-grp1-langsocials wiki!

## [Projeto](https://github.com/orgs/ICEI-PUC-Minas-PMV-ADS/projects/232)

## Metodologia (Refinar e mover para documentação do projeto)

### Controle de Versão

A ferramenta de controle de versão adotada no projeto foi o
[Git](https://git-scm.com/), sendo que o [Github](https://github.com)
foi utilizado para hospedagem do repositório.

O projeto segue a seguinte convenção para o nome de branches:

- `main`: mais recente versão estável e testada do software
- `dev`: mais recente versão estável e com recursos completos mais recente
- `feat/(nome do issue)`: versão instável para trabalho numa feature, deve ser mergeada na dev após teste, via Pull Request
- `work/(nome do issue)/(nome do desenvolvedor)`: versão instável para trabalho numa feature por um desenvolvedor em especifico, deve ser mergeada na `feat/(nome da isssue)` após teste, via Pull Request
- `release/(etapa 1, etapa 2, .., etapa 6)`: copia da versão mais recente da `main` no momento da entrega da etapa

Quanto à gerência de issues, o projeto adota a seguinte convenção para
etiquetas:

- `doc`: Criar, melhorar ou corrigir documentação
- `bug`: Correção de um erro ou falha
- `feat`: Nova feature ou melhoria em existentes
- `spike`: Dúvida, levantamento, ou descoberta