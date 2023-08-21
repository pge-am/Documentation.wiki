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
     # parâmetro: (double valor) qualquer número de valor inteiro ou de ponto variável  
      public void imprimeValor(double valor){
        if (valor > 100)
          JOptionPane.showMessageDialog(null,"Valor acima do permitido");
        else
          JOptionPane.showMessageDialog(null,"Valor="+valor);
      }

     }