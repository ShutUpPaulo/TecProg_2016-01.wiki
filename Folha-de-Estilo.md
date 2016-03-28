### Folha de Estilo

Folha de Estilo é o termo atribuído a um conjunto de regras de padronização de código pré determinadas que serão utilizadas por um determinada empresa ou em um projeto. As regras contidas no documento a seguir apresentam normas que serão aplicadas no projeto EuVou.

***


#### 1. Convenções de Nomeclatura

**1.1** Usar Camel Case para nomes de variáveis;

**1.2** Usar Camel Case para nomes de métodos e seus parâmetros;

_Camel Case_ é a denominação em inglês para a técnica de escrever palavras ou frases, onde a primeira palavra é iniciada com letra minúscula e as demais iniciadas com letra maiúscula e unidas sem espaços. É o padrão adotado no código-fonte deste projeto para a nomes de variáveis, métodos e seus parâmetros. 

Exempo de declaração de variável:

    private int idUser;

**1.3** O nome do método deve dizer o que ele faz. Não há necessidade de comentar o que o método faz, se seu nome é evidente.

Exemplo de método:

    public String searchUserById(int idUser){
        return this.executeConsult("SELECT * from vw_user WHERE idUser="+idUser+"").toString();
    }

**1.4** Usar Pascal Case para nomes de classes

_Pascal Case_ é uma técnica semelhante ao Camel Case, porém escrevem-se as palavras iniciando com a letra maiúscula. No projeto será utilizada para a nomeação de classes.

Exemplo de classe: 

    public class EventException extends Exception{
        public EventException(String message) {super(message);}
    }

**1.5** Utilizar nomes significativos para nomear variáveis e não utilizar abreviações.

Exemplo:

    private boolean isUsernameValid;
    private String birthDate;

**1.6**  Não use nome de variáveis com um único caractere como _i_, exceto em laços de repetição.

#### 2. Indentação e Espaçamento

**2.1** Usar TAB para indentação, com tamanho 4.

**2.2** Usar uma linha em branco para separar grupos lógicos de código.

Exemplo:

    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {

        // Inflate the layout for this fragment
        View view = inflater.inflate(R.layout.fragment_disable_account, container, false);

        Button yesButton = (Button)view.findViewById(R.id.button_yes_id);
        yesButton.setOnClickListener(this);

        Button noButton = (Button)view.findViewById(R.id.button_no_id);
        noButton.setOnClickListener(this);

        return view;
    }

**2.3** A chave de abertura deve ser colocada na mesma linha da função, estrutura de repetição ou condicional, e a chave de fechamento deve estar um nível atrás do código dentro das chaves.

**2.4** Deve ser colocado um espaço depois de cada operador, método e atributo.

Exemplo:

            for(int i = 1; i < eventCategories.length; ++i){
                text += (", " + eventCategories[i]);
            }

#### 3. Comentários

**3.1** Os comentários devem ter a mesma indentação do código.

**3.2** Os comentários devem iniciar-se com letra maiúscula e finalizados com ponto final.

**3.3** Deve-se comentar inicialização de variáveis justificando o motivo do valor inicial.

**3.4** Os comentários devem ser escritos no idioma da linguagem de programação.

**3.5** Deve-se usar // para comentários de apenas uma linha, e /* */ para comentários de mais de uma linha.

**3.6** Deve-se usar um espaço depois da abertura do comentário, e antes do fechamento do comentário para os casos de comentários de mais de uma linha.

Exemplo de comentário de uma linha:

    // Inflating menu for logged users.
    if(USER_STATUS != LOGGED_OUT) {
      inflater.inflate(R.menu.home_page_logged_in, menu);
    }

Exemplo de comentário de mais de uma linha:

    /* Gets user's ID by username. 
       OBS: IT'S ASSUMED THAT USERNAME DOES EXIST. */
    public int getUserId(String username) throws org.json.JSONException{
        UserDAO userDAO = new UserDAO(this.activity);
        JSONObject jsonObject = userDAO.searchUserByUsername(username);
        return Integer.parseInt(jsonObject.getJSONObject("0").getString(COLUMN_USER_ID));
    }

**3.7** Deve-se colocar @Override antes de todos os métodos sobrescritos.

Exemplos:

    @Override 
    protected void onCreate (Bundle savedInstanceState) { 
        super.onCreate(savedInstanceState); 
        setContentView(R.layout.activity_search_user); 
    }

#### 4. Boas práticas

**4.1** Não usar números ou strings para indicar valores discretos.

Exemplo:

    enum Position{
       Museu, 
       Parque,
       Teatro,
       Shop,
       Unidade
    }

    switch (position) {
        case Position.Museu:
            aux = "Museu";
            break;
        case Position.Parque:
            aux = "Parque";
            break;
        case Position.Teatro:
            aux = "Teatro";
            break;
        case Position.Shop:
            aux = "shop";
            break;
        case Position.Unidade:
            aux = Unidade;
            break;
    }
 
**4.2** Use constantes no lugar de números fixos no código.

Exemplo:

    class DatabaseConfig{

        const HOST = "mysql.hostinger.com.br";
        const USERNAME = "u956965464_euvou";
        const PASSWORD = "loveteam";
        const DATABASE_NAME = "u956965464_euvou";
    }

**4.3** Um método deve fazer apenas uma tarefa.

Exemplo:

    public String deleteEvent(Event event) { 
        return this.executeQuery("DELETE FROM tb_event WHERE idEvent ="+event.getIdEvent()); 
    }
