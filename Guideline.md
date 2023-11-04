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

## Camada Controller 

