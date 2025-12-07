# Definições gerais (Conceitos em vários métodos)
- 'static' um valor/método estático é igual em todas as instâncias da classe, então pode ser acessado sem a necessidade de uma referência á instância específica.
- 'Future': método cujo retorno não é imediato e pode demorar para acontecer.
- 'async': método que pode ser executado paralelamente ao resto do código, de modo assíncrono.
- 'await' o método para momentaneamente para aguardar o retorno do método chamado em seguida.
São utilizados juntos para aguardarem o retorno da api antes de prosseguir.
- 'SetState' chamado sempre que a página é atualizada para seus conteúdos mostrarem dados novos.

# Métodos para acessar a api

## Método para obter o token de autenticação:

```dart
  static String token = '';
  String bearer = 'Bearer  ';

    static final String url = "https://accounts.spotify.com/api/token";
    static final Map<String, String> getTokenHeader = {
      'Content-Type': 'application/x-www-form-urlencoded',

    };
    static final Map<String, dynamic> getTokenBody = {
      'grant_type': 'client_credentials',
      'client_id': '812fba41412b4046af697d062d299663',
      'client_secret': 'bd07605f242c4b4998622b1177224dd2'
    };

    static final Map<String, String> apiCallHeader = {
        'Authorization': 'Bearer $token',
    };
```

<ul>
- bearer é a mensagem que precisa ser enviada com a api para utlilizar o token
- 
- Url, getTokenHeader e o atributo ‘grant_type’ na lista tokenBody são padrões que o spotify pede para os pedidos comuns. 
Os atributos clientId e clientSecret são obtidos na plataforma para desenvolvedores. 
- Na página https://developer.spotify.com/dashboard é necessário fazer login em uma conta do spotify e criar um projeto, marcando a WebApi para ser utilizada. Após criar o projeto, o spotify te fornece um Id e um ‘segredo’ que podem ser colocados nesses atributos. 
- apiCallHeader os junta em uma mensagem formatada para o cabeçalho de pedidos do spotify.


</ul>
<br>
<br>

## GetToken
```dart
   static Future<void> getToken() async {
        final apiReturn = await http.post(
          Uri.parse(url),
          headers: getTokenHeader,
          body: getTokenBody, 
        );

        if (apiReturn.statusCode == 200 || apiReturn.statusCode == 201) {
          final Map<String, dynamic> apiReturnData = json.decode(apiReturn.body);
          
          token = apiReturnData["access_token"];

        } else {

          print(apiReturn.statusCode);

        }
    }
``` 


O método é Future e assíncrono pois sempre é necessário esperar o retorno da api. Então usa o método [http.post](http://http.post/) do pacote ‘http’ para realizar um pedido à api. No pedido, o link para pedir o token é convertido em uri e o corpo e cabeçalho do pedido são atribuídos com os valores já mencionados. Esse método é marcado como await para que o resto do código espere seu resultado para ser compilado.

<br>
Se o retorno tiver código 200 ou 201, indicando sucesso do pedido, pega os dados retornados em json e atribui o retorno a uma lista para que o token possa ser obtido. Se não, o método 'print' mostra a mensagem de erro no console.

<br>
<br>

# Programação do APP
## Método para lançamentos recentes

```dart
Map<String,dynamic> latestAlbums = {};


    Future<void> getrecentAlbum() async{
      await TokenGetter.getToken();
        final apiReturn = await http.get(
          
          Uri.parse('https://api.spotify.com/v1/browse/new-releases'),
          headers: TokenGetter.apiCallHeader,
        );
          if (apiReturn.statusCode == 200 || apiReturn.statusCode == 201) {
          print(apiReturn.body);
          final Map<String, dynamic> apiReturnData = json.decode(apiReturn.body);

          latestAlbums = apiReturnData['albums']['items'];

          setState(() {
            latestAlbums
          });

        } else {

            print(apiReturn.statusCode);
        }
    }
```
- latestAlbums: guarda o retorno do json da api para utilizar vários de seus dados depois. ['albums]['items'] é o local do json com a lista de álbuns.
- Faz um pedido na api pelo link que mostra os últimos lançamentos com o token da classe que pega ele usando uma referência estática.

## Método para busca de artista

```dart
 final searchController = TextEditingController();


TextField(
 controller: searchController,
),
 IconButton(
    onPressed: (){
      search = searchController.text;
      searchArtist(searchController.text);
      },
      icon: Icon(Icons.search)
      ),
```
TextField: Widget caixa de texto onde o usuário pode digitar.
searchController: é atribuído à caixa de texto e armazena o que for digitado nela
IconButton: botão de  pesquisa, ao ser clicado chama o método para encontrar o artista com o texto digitado.

```csharp
    Future<void> searchArtist(String search) async{
      await getArtistApiData(search);
      Navigator.push(
          context, MaterialPageRoute(builder: (context) => ArtistPage()));
    }
```
Apenas utilizado para aguardar o retorno da api para abrir a próxima página.

```dart
    Future<void> getArtistApiData(String searchName) async{
        await TokenGetter.getToken();

        final apiReturn = await http.get(
          
          Uri.parse('https://api.spotify.com/v1/search?q="'+searchName+'"&type=artist'),
          headers: TokenGetter.apiCallHeader,
        );
          if (apiReturn.statusCode == 200 || apiReturn.statusCode == 201) {

          final Map<String, dynamic> apiReturnData = json.decode(apiReturn.body);

          searchResult = apiReturnData['artists']['items'][0];
          ShowArtist.artistApi = searchResult;
          ShowArtist.artistId = searchResult['id'];

          print(searchResult);
 
          setState(() {
            artist;
            searchResult;
          });

        } else {
          print(apiReturn.statusCode);
        }     
    }
```
Aguarda o método de token obtê-lo e faz uma pesquisa no spotify com a 'query' com o texto  escrito pelo usuário na categoria de artistas, colocando os valores do primeiro artista encontrado na classe da página de artista.

## Métodos para os álbums e músicas de um artista

```dart
Future<void> getAlbum() async{

  String getUrl = 'https://api.spotify.com/v1/artists/$artistId/albums?limit=6';

  final apiReturn = await http.get(
        

  Uri.parse(getUrl),
          headers: TokenGetter.apiCallHeader,
        );
          if (apiReturn.statusCode == 200 || apiReturn.statusCode == 201) {
          //print('apiReturn body: ${apiReturn.body}');

          final Map<String, dynamic> apiReturnData = json.decode(apiReturn.body);

          albumName = apiReturnData['items'][0]['name'];
          albumImage = apiReturnData['items'][0]['images'][0]['url'];
          setState(() {
            albumImage;
            albumName;
          });

        } else {
          print(apiReturn.statusCode);
        }     
}
Busca o álgum com o id do artista já obtido

