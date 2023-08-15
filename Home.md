
# Visão Geral
1. [Branches nomenclatura](#Branches-nomenclatura)
2. [Workflow](#Workflow)
3. [Release versões](#Release-versões)
3. [Aplicando regras no projeto](#Release-versões)

# Branches nomenclatura

A nomenclatura das branches utilizadas estão representadas na imagem abaixo:
![image](https://github.com/pge-am/Documentation/assets/142230044/34241c3e-99aa-422a-809e-d933f62f244d)

`release`: versão de entrega do projeto <br>
`main`: branch estável do projeto <br>
`feature`: utilizada para o desenvolvimento de funcionalidades. Ex: *feature/create_pge_home* <br>
`bugfix`: utilizada para correção de erros referentes ao projeto. Ex: *bugfix/adjust_error_color* <br>
`hotfix`: utilizada para ajustes em produção. Ex: *hotfix/missing_register_message* <br>

# Workflow
O workflow está representado na imagem a seguir:
![image](https://github.com/pge-am/Documentation/assets/142230044/27c58ca1-24df-4ccc-ae96-ed03db68a6ef)

Ao serem criados os pull requests(PRs) das branches **feature** e **bugfix** é preciso uma aprovação de outros desenvolvedores para elas serem mergeadas na branch `main`. O mesmo vale para a branch **hotfix** que será mergeada na branch `release`.   

# Aplicando regras no projeto


