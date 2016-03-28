### Folha de Estilo

Folha de Estilo é o termo atribuído a um conjunto de regras de padronização de código pré determinadas que serão utilizadas por um determinada empresa ou em um projeto. As regras contidas no documento a seguir apresentam normas que serão aplicadas no projeto EuVou.

***


#### Convenções de Nomeclatura

##### 1. Usar Camel Case para nomes de variáveis;
##### 2. Usar Camel Case para nomes de métodos e seus parâmetros;

_Camel Case_ é a denominação em inglês para a técnica de escrever palavras ou frases, onde a primeira palavra é iniciada com letra minúscula e as demais iniciadas com letra maiúscula e unidas sem espaços. É o padrão adotado no código-fonte deste projeto para a nomes de variáveis, métodos e seus parâmetros. 

Exempo de declaração de variável:

    private int idUser;

Exemplo de método:

    public String searchUserById(int idUser){
        return this.executeConsult("SELECT * from vw_user WHERE idUser="+idUser+"").toString();
    }

##### 3. Usar Pascal Case para nomes de classes

_Pascal Case_ é uma técnica semelhante ao Camel Case, porém escrevem-se as palavras iniciando com a letra maiúscula. No projeto será utilizada para a nomeação de classes.

Exemplo de classe: 

    public class EventException extends Exception{
        public EventException(String message) {super(message);}
    }

##### 4. Utilizar nomes significativos para nomear variáveis e não utilizar abreviações
Exemplo:

    private boolean isUsernameValid;
    private String birthDate;

##### 5.  Não use nome de variáveis com um único caractere como _i_, exceto em laços de repetição.

