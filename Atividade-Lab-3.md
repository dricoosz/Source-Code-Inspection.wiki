# Aqui encontra-se toda a documentação da atividade!

(DOCUMENTAÇÃO) Inconsistência declaração casos de Uso
SEVERIDADE:| MÉDIA
TIPO DO PROBLEMA:| INCONSISTÊNCIA
DESCRIÇÃO:| No caso de uso, o sistema sugere "Um único bilhete de transporte é impresso.", mas no diagrama é sugestivo uma quantidade de bilhete.

(DOCUMENTAÇÃO) INCONSISTÊNCIA CASO DE USO BILHETE UNICO
SEVERIDADE:| MÉDIA
TIPO DO PROBLEMA:| INCONSISTÊNCIA
DESCRIÇÃO:| O Caso de Uso solicitar Bilhete, não está de acordo com o que é descrito em seu documento, e nem com seu objetivo, o que ele proporciona é a visualização do Saldo

(DOCUMENTAÇÃO) OMISSÃO CANCELAMENTO
SEVERIDADE:| ALTA
TIPO DO PROBLEMA:| OMISSÃO
DESCRIÇÃO:| O sistema em momento algum, apresenta a opção de cancelamento e encerar a operação caso o usuário desista de realizar o procedimento.

# Aqui encontra-se todo o código da atividade!
Classe: TicketMachine 
Não existe mensagem de aviso de quanto o usuário deve inserir caso o valor dê inválido.
Categoria: omissão
Severidade: média

    public void inserir(int quantia) throws PapelMoedaInvalidaException {
        boolean achou = false;
        for (int i = 0; i < papelMoeda.length && !achou; i++) {
            if (papelMoeda[1] == quantia) {
                achou = true;                                            
                b.bilhete();                
            }            
        }
        if (!achou) {
            System.out.print("O valor que você deve inserir é :" + this.valor);
        }
        if (!achou) {
            throw new PapelMoedaInvalidaException();
        }
        this.setSaldo(this.saldo + quantia);               
    }      

Classe: TicketMachine 
Falta método setSaldo()na classe TicketMachine
Categoria: omissão
Severidade: alta

    public void setSaldo(int saldo) {
        this.saldo = saldo;
    }

Classe: TicketMachine 
Se cliente não souber que deve solicitar o troco, não receberá de volta o dinheiro. Deve haver uma mensagem avisando.
Categoria: omissão
Severidade: alta

    public String imprimir() throws SaldoInsuficienteException {
        if (saldo < valor) {
            throw new SaldoInsuficienteException();
        }
        if (saldo != 0){
            System.out.println("Você tem troco a receber! ");
        }
        String result = "*****************\n";
        result += "*** R$ " + saldo + ",00 ****\n";
        result += "*****************\n";
        return result;
    }

Classe: TicketMachine
O Caso de Uso solicitar Bilhete, não está de acordo com o que é descrito em seu documento, e nem com seu objetivo, o que ele proporciona é a visualização do Saldo
Categoria: Insistência
Severidade: Média
Correção:

class Bilhete {    
        
    protected int bilhete;      
    
    public int bilhete(){
        return 1;
    }
    
}

Bilhete b = new Bilhete();
public void inserir(int quantia) throws PapelMoedaInvalidaException {
        boolean achou = false;
        for (int i = 0; i < papelMoeda.length && !achou; i++) {
            if (papelMoeda[1] == quantia) {
                achou = true;                                            
                b.bilhete();                
		  System.out.println(“Bilhete Emitido”);
            }            
        }
        if (!achou) {
            throw new PapelMoedaInvalidaException();
        }
        this.saldo += quantia;
    }


Classe > TicketMachine
O sistema não atende aos requisitos, não informa ao usuário se o saldo é insuficiente para compra de cartão.
Categoria: Comissão
Severidade: Alta
Correção:
public String imprimir() throws SaldoInsuficienteException {
        if (saldo < valor) {
            System.out.println("O saldo é insuficiente!\n");
            throw new SaldoInsuficienteException();
        }
        String result = "**************\n";
        result += " R$ " + saldo + ",00 *\n";
        result += "**************\n";
        return result;
    }


Classe > TicketMachine
O sistema não atende aos requisitos, deveria reiniciar a nova tela quando a nota fosse retirada, mas ela não tem essa validação.
Categoria: Comissão
Severidade: Alta
Correção:
public void inserir(int amount) throws PapelMoedaInvalidaException {
        boolean achou = false;
        int dinheiro = -1;
        System.out.println("Aguarde. O sistema está validando as notas.");
        for (int i = 0; i < papelMoeda.length && !achou; i++) {
            if (papelMoeda[i] == amount) {
                achou = true;
            }
            dinheiro = i;

        }	
        if (!achou) {
            while (!achou) {
                reembolso(dinheiro);
                System.out.println("Nota não aceita, por favor, retire para reiniciar!");
                if (dinheiro == -1) {
                    achou = true;
                } else {
                    dinheiro = -1;
                }
            }
            throw new PapelMoedaInvalidaException();
        } else {
            System.out.println("A nota de papel moeda $" + papelMoeda[dinheiro] + " foi aceita");
            this.saldo += amount;
            System.out.println("O saldo atual é: " + saldo);
        }
    }
   .
   .
   .
void reembolso(int i){
        papelMoeda[i]--;
    }


