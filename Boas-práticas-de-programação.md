# ** Endentação**

Para um código mais legível, com objetivo de facilitar a compreensão do código

Em vez de:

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

Opte por:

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