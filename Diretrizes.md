# Visão Geral
1. [Diretrizes](#Diretrizes)
2. [Padronização](#Padronização)

# Diretrizes
Cada responsabilidade deve ser uma **classe**, porque uma responsabilidade é um eixo de mudança.
O princípio da responsabilidade única não se limita somente a classes, ele também pode ser aplicado em métodos e funções, ou seja, tudo que é responsável por executar uma ação, deve ser responsável por apenas aquilo que se propõe a fazer.

Ao invés de
```
 class Order() {
    fun calculateTotalSum(){}
    fun getItems(){}
    fun getItemCount(){}
    fun addItem(){}
    fun deleteItem(){}

    fun printOrder(){}
    fun showOrder(){}

    fun load(){}
    fun save(){}
    fun update(){}
    fun delete(){}
}
```
Prefira
```
class Order() {
    fun calculateTotalSum(){}
    fun getItems(){}
    fun getItemCount(){}
    fun addItem(){}
    fun deleteItem(){}
}

class OrderRepository() {
    fun load(){}
    fun save(){}
    fun update(){}
    fun delete(){}
}

class OrderViewer(){
    fun printOrder(){}
    fun showOrder(){}
}

```


# Padronização

## Funções e variáveis
```
var completeName: String
var isStudent = false 

fun myFunctionExample(){}
fun isMyFunctionTrue(): Boolean {} //Inicia com is funções que retornam booleano
```

## Assets

### Imagens
Iniciar com **bg** para imagens que serão utilizadas como background e **img** para demais imagens. <br>
Estrutura: `classificação_localizador_descrição` <br>
_classificação_: bg ou img <br>
_localizador_: local onde será utilizada <br>
_descrição_: nome da imagem <br>
```
bg_home_page
img_editPage_avatar
img_home_avatar
```

### Ícones
```
ic_descrição_do_ícone
Ex: 
ic_logo_pge
```

