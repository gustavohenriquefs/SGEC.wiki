# Comandos
Esta seção detalha os principais comandos utilizados na configuração, manutenção e testagem do projeto

> **_NOTA:_**  Para utilizar o debugger remoto com o vscode é necessário o arquivo `.vscode/launch.json`.
## Instalação 
* ```mvn clean package``` instala todas as dependências usadas e compila o projeto
* ```mvn clean package -DskipTests``` realiza a mesma instalação do comando anterior, mas sem executar testes
* ```mvn -B package --file pom.xml``` usa a estratégia de build definida no arquivo pom.xml, cria um .jar com uma snapshot do projeto 
## Execução 
* ```mvn javafx:run``` inicializa a interface gráfica de acordo com o método `start` na classe **App**
* ```mvn test``` executa os testes unitários
## Debugging
* ```mvn javafx:run@debug```
* ```mvnDebug test -DforkCount=0``` executa os testes com debugger ativado e utilizando a mesma jvm do projeto (por padrão `mvn test` utiliza uma jvm própria)
# Extensões
Esta seção detalha extensões de IDE recomendadas para maior produtividade de acordo com as tecnologias usadas 
* [Extension Pack for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack) (vscode)
* [SceneBuilder extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=bilalekrem.scenebuilderextension) (vscode)
# Arquivos
Esta seção detalha arquivos de configuração recomendados, mas não obrigatórios, para a configuração do projeto

* [.vscode/launch.json](https://gist.github.com/Joao-Pedro-P-Holanda/22d41b6362bdd59bc4ae2a1e2165dc2d) - arquivo com as configurações do debugger na porta 8000
* [formatter eclipse](https://github.com/google/styleguide/blob/gh-pages/eclipse-java-google-style.xml) - arquivo com configurações de formatação automática

# Apêndice
Esta seção trata de outras configurações usadas com menor frequência e/ou não relacionadas diretamente ao desenvolvimento

* **Importar as imagens de toda a modelagem presente no arquivo .astah**: `astah-command -image cl -f "~/Modelagem SGEC.asta" -o doc/modelagem`