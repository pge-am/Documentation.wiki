# Visão Geral
1. [Branches nomenclatura](#Branches-nomenclatura-Title)
2. [Workflow](#Workflow-subtitle-1)
3. [Versões da release](#Release-versões-subtitle-2)
4. [Aplicando regras no projeto](#Release-versões-subtitle-3)

# Branches nomenclatura

A nomenclatura das branches utilizadas estão representadas na imagem abaixo:
![image](https://github.com/pge-am/Documentation/assets/142230044/f43ee76f-2038-4f60-b30b-936fab1c9c01)


`release`: versão de entrega do projeto <br>
`main`: branch estável do projeto <br>
`feature`: utilizada para o desenvolvimento de funcionalidades. Ex: *feature/create_pge_home* <br>
`bugfix`: utilizada para correção de erros referentes ao projeto. Ex: *bugfix/adjust_error_color* <br>
`refactor`: alteração que não corrige bugs ou adiciona novas funcionalidades. Ex: *refactor/break_down_bloated_function* <br>
`update`: alteração em arquivos ou linhas de código que não afetam o código-fonte, como documentação ou comentários. Ex: *update/add_gifs_to_readme* <br>
`test`: adição de casos de teste. Ex: *test/incomplete_form_submission* <br>
`hotfix`: utilizada para ajustes em produção. Ex: *hotfix/missing_register_message* <br>

# Workflow
O workflow está representado na imagem a seguir:
![image](https://github.com/pge-am/Documentation/assets/142230044/27c58ca1-24df-4ccc-ae96-ed03db68a6ef)

Ao serem criados os pull requests(PRs) das branches **feature** e **bugfix** é preciso uma aprovação de outros desenvolvedores para elas serem mergeadas na branch `main`. O mesmo vale para a branch **hotfix** que será mergeada na branch `release`.   

# Versões da release
* A cada versão criada da release, deve-se adicionar uma tag com a versão.<br>
![image](https://github.com/pge-am/Documentation/assets/142230044/91a98680-ecca-444a-a45a-4bbf07e21034)<br>
* Para aplicar a tag siga o seguinte passo:<br>
![image](https://github.com/pge-am/Documentation/assets/142230044/cc4f2b64-cd2c-40ba-a074-d392c8b15bce)<br>


# Aplicando regras no projeto
Deve-se aplicar as seguintes regras para as branches `main` e `release`: <br>
1. Siga os passos **Settings** > **Branches** > **Add branch protection rule**<br>
![image](https://github.com/pge-am/Documentation/assets/142230044/3c45db60-e4dd-4ec0-86d0-68ee18071fc4)<br>
2. Para controle das branches, principalmente da release, adicione a seguinte regra<br>
![image](https://github.com/pge-am/Documentation/assets/142230044/724fad45-fb41-485e-8c76-d7901043e583)<br>

