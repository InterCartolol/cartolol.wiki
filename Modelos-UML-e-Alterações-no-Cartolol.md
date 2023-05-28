# Modelo UML e Alterações no Cartolol

## Diagrama de Componentes e Implementação
![ComponentesEImplantacao](https://i.imgur.com/Rmp17xE.jpeg)
### Alterações:

Toda vez que ocorria a expansão da **Sidebar** nas telas: _Escalação_, _Perfil_ e _Ranking_, o sistema realizava uma chamada individual para a API solicitando os dados de usuário (nome de usuário e foto de perfil). Concluímos que essa prática era extremamente desnecessária, pois a partir de um momento que já foram solicitados esses dados uma primeira vez, é possível armazená-los de forma local. Sendo assim, migramos a chamada de API da **Sidebar** para a tela de _Escalação_ (como mostrado no diagrama a cima), já que ela fazia requisição de dados do usuário nativamente, otimizando a forma de carregar os dados dispensando chamadas repetidas e desnecessárias a API, migrando o armazenamento e a coleta dos dados não sensíveis para os cookies. Com isso o sistema foi otimizado tanto em desempenho quanto em código, sendo possível descartar partes redundantes.

## Diagrama de Caso de Uso
![CasoDeUso](https://i.imgur.com/sDpFose.png)

No _Cartolol_ existem dois tipos de usuários, sendo eles: Administradores e Usuários convencionais.
* **Administrador:** Gerencia o _Cartolol_ em si, tendo como funções: Gerenciar Mercado (abrir e fechar o mercado e passar rodadas), Gerenciar times e seus jogadores e seus respectivos pontos (adicionar, remover e editar informações).
* **Usuário convencional:** Tem como funções utilizar o _Cartolol_ em si, sendo criando ou entrando em sua conta, escalar jogadores, editar suas informações de usuário (foto e senha) e verificar o Ranking de pontuações de jogadores.
