# Endentação

Para um código mais legível, com objetivo de facilitar a compreensão do código

Ao invés de:

    package br.com.javamagazine;
    class Vendas implements InterfaceVendas{
    public String nomeCliente;
    protected String descProduto;
    private double valor=50;
    public double altera_valor(double valor){
    this.valor = valor;
    return valor;
    }
    public void imprime(double valor){
    if (valor>100)
    JOptionPane.showMessageDialog(null,"Valor acima do permitido");
    else JOptionPane.showMessageDialog(null,"Valor="+valor);
    }
    }

Prefira:

    package br.com.javamagazine;

    import javax.swing.JOptionPane;

    class Vendas implements InterfaceVendas {

      public String nomeCliente;
      protected String descProduto;
      private double valor = 50;

      public double alteraValor(double valor){
        this.valor = valor;
        return valor;
      }

      public void imprimeValor(double valor){
        if (valor > 100)
          JOptionPane.showMessageDialog(null,"Valor acima do permitido");
        else
          JOptionPane.showMessageDialog(null,"Valor="+valor);
      }

     }

# Comentários e Documentação

Sempre busque documentar o projeto, descrevendo a especificação necessárias do código. Desta maneira, qualquer pessoa poderá analisar um arquivo de documentação, mesmo que este não apresente o código fonte.

     # método de impressão de valor
     # parâmetro: (double valor) qualquer número de valor inteiro ou de ponto flutunte
      public void imprimeValor(double valor){
        if (valor > 100)
          JOptionPane.showMessageDialog(null,"Valor acima do permitido"); # caixa de visualização 
        else
          JOptionPane.showMessageDialog(null,"Valor="+valor);
      }

     }

# Complexidade de código

1.Preferir funções menores

 - Para cada função, identifique sua principal responsabilidade. Extraia o que sobra para suas próprias funções e módulos. Fazer isso também facilita a reutilização do código.

2.Reduzir o número de estruturas de decisão

 - Optar sempre por soluções mais simples, evitando complexidade de código.

3.Código duplicado e reuso de código
 
 - extraindo de funções e métodos maiores de código comuns para seus próprios métodos/funções dedicados.
 - extraindo funções utilitárias genéricas em pacotes que podem ser reutilizados por toda a organização.

4.Remover Código Obsoleto

 - Utilizando a IDE ou outra ferramenta, procure sempre eliminar blocos e linhas de código não utilizadas

5.Não Reinvente a Roda

 - Procure sempre se inteirar do que já existe ou esta em execução, aproveitando soluções e as adaptando ao problema atual 


