### Stylesheet

This document is a set of code conventions to be used at EuVou project. 

* 1. [[Naming|Stylesheet#1-naming]]
* 2. [[Formatting|Stylesheet#2-formatting]]
* 3. [[Comments|Stylesheet#3-comments]]
* 4. [[Good Practices|Stylesheet#4-good-practices]]
* 5. [[Exception|Stylesheet#5-exception]]

***

#### 1. Naming

**1.1.** Use Camel Case to name attributes.

**1.2.** Use Camel Case to name methods and parameters.

_Camel Case_ is a naming convention to write words and phrases, in which the first word is initialized by lower case letter, and the others words beggins with a capital letter, and are united without whitespaces.

Attribute declaration example:

    private int idUser;

**1.3.** The method name should represent what it does, using a verb.

Method naming example:

    public String searchUserById(int idUser){
        return this.executeConsult("SELECT * from vw_user WHERE idUser="+idUser+"").toString();
    }

**1.4.** Use Pascal Case to name classes.

_Pascal Case_ is a naming convention like Camel Case, but the first word beggins with a capital letter. This convention will be used for naming classes in this project.

Class example: 

    public class EventException extends Exception{
        public EventException(String message){
            super(message);
        }
    }

**1.5.** Use meaningful names to naming attributes. Abreviattions should not be used.

Example:

    private boolean isUsernameValid;
    private String birthDate;

**1.6.**  There should be no attributes names with just one character, like `a`, `b`, `c`. Except the character `i` in loopings. 

**1.7.** Constants should be written in Screaming Snake Case.

_Screaming Snake Case_ is a naming convention to write words and phrases, in which the words are separated with one underscore character, no spaces, and all letters are in uppercase.

Example:

    private int USER_STATUS;


**[[Back to top|Stylesheet#stylesheet]]**

#### 2. Formatting

**2.1.** Use TAB to indent, with size 4.

**2.2.** Use a blank line to separate logic groups.

**2.3.** Lines should have less than 90 characters.

Example:

    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState){

        View view = inflater.inflate(R.layout.fragment_disable_account, container, false);

        Button yesButton = (Button)view.findViewById(R.id.button_yes_id);
        yesButton.setOnClickListener(this);

        Button noButton = (Button)view.findViewById(R.id.button_no_id);
        noButton.setOnClickListener(this);

        return view;
    }

**2.4.** The opening brace must be in the same line of the function, loops or conditional structure, and the closing brace must be in a level behind the code.

**2.5.** There should be spaces around operators, comparators, `=`, `:` and `?`.

**2.6.** There should be no spaces after `(`, `[` and before `)`, `]`. 

**2.7.** In loops, there should be one space after semicolons.

**2.8.** There should be no spaces after the method name and after `for`, `if`, `else if` and `switch`.

Example:

            for(int i = 1; i < eventCategories.length; ++i){
                text += (", " + eventCategories[i]);
            }


**[[Back to top|Stylesheet#stylesheet]]**

#### 3. Comments

**3.1.** The comments should have the same indentation as the code.

**3.2.** The comments should start with uppercase and be ended by a end point.

**3.3.** It is necessary to explain (in a comment) the reason of initial value of declared attributes.

**3.4.** The comments should be written in the language used in the code.

**3.5.** It has to be used `//` to comments with just one line and `/*` ... `*/` to comments with more than one line.

**3.6.** It is necessary to put one blank space after the opening of a comment and after the ending of the comment in case of comments with more than one line.

Example of comment with just one line:

    // Inflating menu for logged users.
    if(USER_STATUS != LOGGED_OUT){
      inflater.inflate(R.menu.home_page_logged_in, menu);
    }

Example of comment with more than one line:

    /* Gets user's ID by username. 
       OBS: IT'S ASSUMED THAT USERNAME DOES EXIST. */
    public int getUserId(String username) throws org.json.JSONException{
        UserDAO userDAO = new UserDAO(this.activity);
        JSONObject jsonObject = userDAO.searchUserByUsername(username);
        return Integer.parseInt(jsonObject.getJSONObject("0").getString(COLUMN_USER_ID));
    }

**3.7.** Must be placed @Override before all the methods overriden.

Example:

    @Override 
    protected void onCreate(Bundle savedInstanceState){ 
        super.onCreate(savedInstanceState); 
        setContentView(R.layout.activity_search_user); 
    }


**[[Back to top|Stylesheet#stylesheet]]**


#### 4. Good Practices 

**4.1.** Numbers or strings can not be used to indicate discret values.

Example:

    enum Position{
       Museu, 
       Parque,
       Teatro,
       Shop,
       Unidade
    }

    switch(position){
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
            category = "Unidade";
            break;
    }
 
**4.2.** Use constants instead of fixed numbers in the code.

Example:
    
    private final int LOGGED_OUT = -1;

**4.3.** A method must do only one task.

Example:

    public String deleteEvent(Event event){ 
        return this.executeQuery("DELETE FROM tb_event WHERE idEvent ="+event.getIdEvent()); 
    }

**4.4.** Every `if` must have a corresponding `else`.

**4.5.** The main flow must be in the `if` and the alternative flow must be in the `else`

Example:

    if(idUser != -1){
        fillList();
    }else{
        Toast.makeText(getActivity().getBaseContext(), "Sem eventos recomendados!", Toast.LENGTH_LONG).show();
    }

#### 5. Exception

**5.1.** In a `catch`, should be capted the specific exception, not the generic.



 **[[Back to top|Stylesheet#stylesheet]]**