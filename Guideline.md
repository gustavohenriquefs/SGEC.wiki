# Recomendações para o desenvolvimento

Esta página trata das principais práticas recomendadas para uma maior eficiência e reúso da aplicação, visando padronizar todo o código criado e disponibilizar uma 'source of truth' para os desenvolvedores. As próximas seções exemplificam essas práticas para cada camada da aplicação.

## Camada DAO

### 1. Incluir os métodos de vincular e desvincular dentro da classe DAO da entidade mais fraca. 

No caso de uma entidade que esteja relacionada com outra entidade por meio de uma tabela auxiliar (relação muitos para muitos), a forma recomendada de realizar esse vínculo pela aplicação é incluir os detalhes da query de vínculo como responsabilidade da entidade fraca, dessa forma, o encapsulamento é mantido, e o DAO da EntidadeForte cumprirá o princípio open-closed. 
#### Errado        
```java 
public class EntidadeForteDAO{ 
     public boolean vincularEntidadeFraca(int idEntidadeForte, int idEntidadeFraca){ 
        String query = "INSERT INTO tabela_vinculo VALUES(?,?)";
        Statement statement = connection.prepareStatement(query);
        statement.setInt(1,idEntidadeForte);
        statement.setInt(2,idEntidadeFraca);
        ...
        return sucesso;
    } 
}
```
#### Correto
```java 
public class EntidadeForteDAO{ 
     public boolean vincularEntidadeFraca(int idEntidadeForte, int idEntidadeFraca){ 
        EntidadeFracaDAO entidadeFracaDAO = new EntidadeFracaDAO(getConnection());
        return entidadeFracaDAO.vincularEntidadeForte(idEntidadeForte,idEntidadeFraca);
    } 
}
public class EntidadeFracaDAO{
    public boolean vincularEntidadeForte(int idEntidadeForte, int idEntidadeFraca){ 
        String query = "INSERT INTO tabela_vinculo VALUES(?,?)";
        Statement statement = connection.prepareStatement(query);
        statement.setInt(1,idEntidadeForte);
        statement.setInt(2,idEntidadeFraca);
        ...
        return sucesso;
    } 
}
```
### 2. Utilizar `executeUpdate` para métodos de atualização e remoção
Ao executar uma query de update ou delete com o método `execute`dentro de um bloco try, existe a possibilidade de nenhuma alteração ser feita e obtermos um resultado true, ao usar `executeUpdate` podemos verificar o número de alterações e realizar o tratamento adequado.

#### Errado
```java
public boolean updateEntidade(Entidade entidade){
 String query = "UPDATE <entidade> SET <coluna>=? WHERE id_entidade=?"
 try {
     PreparedStatement statement = connection.prepareStatement(query);
     statement.setObject(1, entidade.getNovoValor();
     statement.setInt(2,entidade.getId());
     statement.execute(); //executa normalmente, mesmo sem alteracoes
     statement.close();
     return true; 
 }
 catch(SQLException e) {
     return false;
 }
} 
```
#### Correto

```java
public boolean updateEntidade(Entidade entidade){
 String query = "UPDATE <entidade> SET <coluna>=? WHERE id_entidade=?"
 try {
     PreparedStatement statement = connection.prepareStatement(query);
     statement.setObject(1, entidade.getNovoValor();
     statement.setInt(2,entidade.getId());
     int numAlteracoes = statement.executeUpdate(); // executa a query e mostra o numero de alteracoes
     statement.close();
     return numAlteracoes > 0; 
 }
 catch(SQLException e) {
     return false;
 }
} 
```

## Camada Controller 
### 1. Carregar conteúdo de arquivos .fxml usando a classe abstrata `Parent`
A interface da maioria dos componentes de interação está definida em um arquivo .fxml, para incluir esses componentes em tempo de execução é necessário utilizar a classe FXMLLoader junto do URL ou caminho desse componente. Ao usar o método load, toda a hierarquia de Panes é adicionada ao Stage (a tela). 

A justificativa para usar a classe `Parent` é que: não é necessário saber qual o Pane principal do componente, seguindo o princípio de substituição de Liskov.
#### Errado
```java
public void addPreview(){
    FXMLLoader loader = new FXMLLoader("path/componente");
    VBox componente = (VBox) loader.load(); //alteracoes na hierarquia do componente causariam erro aqui
    paneComponentes.getChildren().add(componente);
}
``` 

#### Correto
```java
public void addPreview(){
    FXMLLoader loader = new FXMLLoader("path/componente");
    Parent componente = loader.load();
    paneComponentes.getChildren().add(componente);
}
``` 
### 2. Guardar o controller da página em que um componente foi carregado
O framework JavaFX não disponibiliza nenhum método para realizar `unload` com o FXMLLoader, portanto, para remover um componente da tela, é preciso ter uma referência de qual instância deve ser removida. Uma forma de realizar isso consiste em guardar o Controller da página que utiliza o componente dentro do Controller deste e ao interagir com a opção de remover, chamar este controller. 

#### Alternativa 
```java
public class SuperController(){
  public void removerPane(Node node){ //metodo que possui a logica para remover um Pane da tela
      ...
  }
}

public class ComponenteController(){
  @FXML
  private Parent root; //pane raiz do componente
  private SuperController superController;
  public void remover(){
      superController.removerPane(this.root);
  }
}
```

### 3. Manipular lista de entidades utilizando o container `ObservableList`
Em uma situação onde existem um conjunto de objetos carregados a partir do banco de dados ou inseridos pelo usuário, utilizar a classe `ObservableList` e os `Listeners` que podem ser adicionados à ela é uma boa opção.
> **_NOTA_:** JavaFX não disponibiliza ObservableStack ou ObservableQueue nativamente
#### Exemplo: usuário insere arquivos ao interagir com a tela, mostrando a última imagem inserida pelo usuário ao lado
![Imagem exemplo](https://github.com/gustavohenriquefs/SGEC/assets/110267046/f7ce1103-fd17-4096-b1f4-5e8dcff2d949)
```java
public class Controller(){
    @FXML
    private Image ultimaImagem;
    private ObservableList<URL> listaLinks;

    public void initialize(){
        listaLinks.addListener(new ListChangeListener<URL>() {
            @Override
            public void onChanged(
                    ListChangeListener.Change<? extends URL> change) {

                if (change.wasAdded()) {
                    image = new Image(change) //setar a imagem usando o link adicionado
                    
                }
                if (change.wasRemoved()) {
                    image = new Image(listaLinks.get(listaLinks.size()-1)) //imagem passa a ser a anterior
                }
            });
        }
    }
```
#### 4. Alterar o conteúdo de um preview sem realizar alterações no banco
Para alterar as informações em um participante ou instituição de forma que possam ser revertidas facilmente, o ideal é realizar as mudanças primeiramente na camada controller, e somente após o usuário salvar essas alterações subir essas alterações para o banco de dados. 

#### Exemplo: alterar os campos de um participante dentro do preview dele
```java
/**
mapa contendo a lista de nodes presentes em um campo antes de ser atualizado, acessada pelo campo especifico
*/
private ObservableMap<Parent, List<Node>> previousChildren = FXCollections.observableHashMap();
...
/**
metodo que substitui um campo com label para um textfield usado na entrada de um novo valor, 

se o usuario confirmar a alteracao com a tecla ENTER entao restaura o campo para o estado anterior e altera o texto existente,

se o usuário cancelar com a tecla ESCAPE, retorna ao estado anterior sem alterações
*/
private void updateField(Labeled labeled, Pane fieldParent) {
        ObservableList<Node> oldNodes = FXCollections.observableArrayList(fieldParent.getChildren());
        previousChildren.put(campoNome, oldNodes);
        TextField textField = new TextField(labeled.getText());
        textField.setOnKeyPressed(event -> {
            if (event.getCode() == KeyCode.ENTER) {
                labeled.setText(textField.getText());
                fieldParent.getChildren().setAll(previousChildren.get(campoNome));
            } else if (event.getCode() == KeyCode.ESCAPE) {
                fieldParent.getChildren().setAll(previousChildren.get(campoNome));
            }
        });
        fieldParent.getChildren().setAll(textField);
    }

```
## Camada Service

### 1. Separar gets de metadados e conteúdo de um arquivo

Ao adicionar um novo arquivo no sistema, o conteúdo dele não será usado imediatamente pela aplicação, por isso, faz-se necessário desacoplar o conteúdo dos metadados ao resgatar um arquivo do sistema de mídia escolhido. Por exemplo, para carregar a lista de arquivos de um evento e mostrar o preview de cada um, só são necessários os metadados, mas ao clicar na opção de baixar um arquivo, a aplicação deve capturar o conteúdo e transferir para um objeto do tipo `java.io.File` e assim poder copiar o conteúdo em um outro diretório do usuário.

```java
public class Service{
    ...
    public ServiceFile getMetadata(String nomeBucket,String chaveArquivo){
      //busca metadados usando as classes especificas da sdk 
      var object = client.getObject(nomeBucket, chaveArquivo);
      var metadata = object.getObjectMetadata();
      Time dataModificacao = metadata.getLastModified().getTime();
      long tamanhoArquivo = metadata.getContentLength();
      return new ServiceFile(dataModificacao,tamanhoArquivo);
    }
   public File getArquivo(String nomeBucket, String chaveArquivo) {
      var object = client.getObject(nomeBucket, chaveArquivo);
      InputStream content = object.getObjectContent();
      File newFile;
      newFile = File.createTempFile(chaveArquivo, findFileSuffix(chaveArquivo));
      newFile.deleteOnExit();
      OutputStream output = new FileOutputStream(newFile, false);
      content.transferTo(output);
      return newFile;
   }
}
```
