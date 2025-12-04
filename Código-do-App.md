# Métodos para acessar a api

## Método para obter o token de autenticação:

```dart
    final String tokenUrl = "https://accounts.spotify.com/api/token";
    final Map<String, String> tokenHeader = {
      'Content-Type': 'application/x-www-form-urlencoded',

    };
    final Map<String, dynamic> tokenBody = {
      'grant_type': 'client_credentials',
      'client_id': '',
      'client_secret': ''
    };
```

<ul>
<li>tokenUrl, tokenHeader e o atributo ‘grant_type’ na lista tokenBody são padrões que o spotify pede para os pedidos comuns. 
Os atributos clientId e clientSecret são obtidos na plataforma para desenvolvedores. </li>
<li>Na página https://developer.spotify.com/dashboard é necessário fazer login em uma conta do spotify e criar um projeto, marcando a WebApi para ser utilizada. Após criar o projeto, o spotify te fornece um Id e um ‘segredo’ que podem ser colocados nesses atributos. </li>
</ul>
<br>
<br>

```dart
    Future<void> getToken() async {
        final apiReturn = await http.post(
          Uri.parse(tokenUrl),
          headers: tokenHeader,
          body: tokenBody,
        );

        if (apiReturn.statusCode == 200 || apiReturn.statusCode == 201) {
          final Map<String, dynamic> apiReturnData = json.decode(apiReturn.body);
         
          token = apiReturn["access_token"];
          getApiData();
        } 
        else {
          print(apiReturn.statusCode);
          print(apiReturn.body);
        }
    }
``` 


O método é Future e assíncrono pois sempre é necessário esperar o retorno da api. Então usa o método [http.post](http://http.post/) do pacote ‘http’ para realizar um pedido à api. No pedido, o link para pedir o token é convertido em uri e o corpo e cabeçalho do pedido são atribuídos com os valores já mencionados. Esse método é marcado como await para que o resto do código espere seu resultado para ser compilado.

<br>
Se o retorno tiver código 200 ou 201, indicando sucesso do pedido, pega os dados retornados em json e atribui o retorno a uma lista para que o token possa ser obtido.

<br>

### Método para pegar dados da api

```dart
    late final Map<String, String> apiCallHeader = {
        'Authorization': 'Bearer $token',
    };
```

Mapa com a autorização para o pedido da api. O tipo mapa é utilizado para facilitar a conversão durante o pedido, mesmo que possua apenas um valor. ‘Bearer’ é o tipo de autorização padrão para os pedidos de dados e a variável token armazena o token de acesso gerado no método anterior.

<br>
<br>

```dart
Future<void> getApiData() async{

        final apiReturn = await http.get(
          Uri.parse("https://api.spotify.com/v1/browse/categories"),
          headers: apiCallHeader
        );

          if (apiReturn.statusCode == 200 || apiReturn.statusCode == 201) {
          final Map<String, dynamic> apiReturnData = json.decode(apiReturn.body);

          setState(() {
            apiReturnData;
          });

        } 
         else {

          print(apiReturn.statusCode);
          print(apiReturn.body);
          }
}

```


Como o outro método, é assíncrono, com o método que realiza o pedido sendo ‘await’ pelos mesmos motivos. Aqui o link transformado varia dependendo do dado buscado na api, com o texto após ‘https://api.spotify.com/v1/’ identificando o conteúdo buscado. Nesse  exemplo, ‘browse/categories’ retorna as várias categorias que contém as músicas e artistas, como gêneros musicais ou lançamentos recentes e classificações do spotify.


<br>
Também verifica se o código retornado pela api indica que a operação funcionou, atribuindo o json retornado a uma variável. Também atualiza o estado da página para que as informações recebidas possam ser mostradas na página.

<br>
Ambos usam o método ‘print()’ para mostrar o código e a mensagem de erro recebida caso o pedido falhe


# Programação do APP

