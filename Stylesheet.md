### Stylesheet

This document is a set of code conventions to be used at EuVou project. 
***

#### 1. Naming

**1.1** Use Camel Case to name variables;

**1.2** Use Camel Case to name methods and parameters;

_Camel Case_ is a naming convention to write words and phrases, in which the first word is initialized by lower case letter, and the others words beggins with a capital letter, and are united without whitespaces.

Variable declaration example:

    private int idUser;

**1.3** The method name should represent what it does.

Method naming example:

    public String searchUserById(int idUser){
        return this.executeConsult("SELECT * from vw_user WHERE idUser="+idUser+"").toString();
    }

**1.4** Use Pascal Case to name classes.

_Pascal Case_ is a naming convention like Camel Case, but the first word beggins with a capital letter. This convention will be used for naming classes in this project.

Class example: 

    public class EventException extends Exception{
        public EventException(String message) {
            super(message);
        }
    }

**1.5** Use meaningful names to naming variables. Abreviattions should not be used.

Example:

    private boolean isUsernameValid;
    private String birthDate;

**1.6**  There should be no variable names with just one character, like `a`, `b`, `c`. Except the character `i` in loopings. 

#### 2. Formatting

**2.1** Use TAB to indent, with size 4.

**2.2** Use a blank line to separate logic groups.

Example:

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

**2.3** The brace should be placed in the same line of the function, repeating structure or conditional, and the lock key must be a level behind the code within the braces.

**2.4** One blank space must exist after each operator, method and attribute.

Example:

            for(int i = 1; i < eventCategories.length; ++i){
                text += (", " + eventCategories[i]);
            }

#### 3. Comments

**3.1** The comments should have the same indentation as the code.

**3.2** The comments should start with uppercase and be ended by a end point.

**3.3** It's necessary to explain (in a comment) the reason of initial value of declared variables.

**3.4** The comments should be written in the language used in the code.

**3.5** It has to use // to comments with just one line and /* */ to comments with more than one line.

**3.6** It's necessary to put one blank space after the opening of a comment anda after the ending of the comment in case of comment with more than one line.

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

**3.7** Must be placed @Override before all the methods overriden.

Example:

    @Override 
    protected void onCreate (Bundle savedInstanceState) { 
        super.onCreate(savedInstanceState); 
        setContentView(R.layout.activity_search_user); 
    }

#### 4. Good Practices

**4.1** Numbers or strings can't be used to indicate discret values.

Example:

    enum Position{
       Museu, 
       Parque,
       Teatro,
       Shop,
       Unidade
    }

    switch (position) {
        case Position.Museu:
            category = "Museu";
            break;
        case Position.Parque:
            category = "Parque";
            break;
        case Position.Teatro:
            category = "Teatro";
            break;
        case Position.Shop:
            category = "shop";
            break;
        case Position.Unidade:
            category = Unidade;
            break;
    }
 
**4.2** Use constants instead of fixed numbers in the code.

Example:

    private final int LOGGED_OUT = -1;

**4.3** A method must do only one task.

Example:

    public String deleteEvent(Event event) { 
        return this.executeQuery("DELETE FROM tb_event WHERE idEvent ="+event.getIdEvent()); 
    }
