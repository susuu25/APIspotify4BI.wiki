# Utilizados em várias páginas
## IconButton
* Na página principal:
  *   A imagem da foto do usuário é um botão que leva para a página de perfil, ao lado dela, um ícone de estrela leva para a página de músicas favoritas
  *   As imagens das playlists, dos lançamentos e indicações são botões que levam, respectivamente, para a página da playlist do usuário (como a página
* Cada música será contida em um botão que enviará para a página da música ao ser clicada
<br>
* Na página do perfil,
  * O ícone da casa retorna à página principal
  * A imagem da playlist envia para a página dessa playlist
<br>
* Na página da banda
  * A imagem da estrela ao lado dos nomes de artistas e músicas também é um botão, que ao clicado, faz você seguir o artista ou adicionar a música aos seus favoritos,  respectivamente
  * A imagem da música leva para sua página.
<br>
* Na página das favoritas 
  * Ao clicar em cada música favorita, a música é aberta em sua página
<br>
* Na página de créditos
  * O ícone da casa retorna para a página incial
  * O ícone da seta retorna para a página do usuário

## ListView

* Widget que contém vários elementos em uma direção, permitindo com que o usuário arraste para mostrar mais elementos. 
* Será usada para mostrar algumas músicas da banda em sua página, as playlists do usuário na página principal e na página do próprio usuário, as capas dos lançamentos, as músicas favoritas e as músicas da banda em sua página.


# Página principal 
## TextField
* Campo que pode receber texto digitado pelo usuário e atribui-lo para uma variável
* Na barra de pesquisa, o termo inserido é utilizado para buscar por uma música dentro da api.


## TextButton
* Como o iconButton, com um texto ao invés de imagem. Na página do artista será utilizado no botão ‘mais’ para mostar outros álbuns
* Na página com uma música, é usado em um botão que mostra o artista principal da música e o álbum dela.
* Na página do usuário, o botão 'Saber Mais' abre a página de créditos da api
* Na página da música, os botões de artista e álbum enviam para a página do artista que a criou


