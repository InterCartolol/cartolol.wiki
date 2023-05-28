## Diagrama de Componentes e Implantação
![ComponentesEImplantacao](https://i.imgur.com/Rmp17xE.jpeg)
### Alterações:
Foi feita a migração de todos as chamadas aos endpoints para um único arquivo, o Endpoints.js, assim aumentando a legibilidade do código e também evitando redundâncias desnecessárias ao se comunicar com o banco.

Toda vez que ocorria a expansão da **Sidebar** nas telas: _Escalação_, _Perfil_ e _Ranking_, o sistema realizava uma chamada individual para a API solicitando os dados de usuário: _nome_ e _foto de perfil_. 

![UsuarioInfoSidebar](https://i.imgur.com/Uz8ad58.png)

Concluímos que essa prática era extremamente desnecessária, pois a partir de um momento que já foram solicitados esses dados uma primeira vez, é possível armazená-los de forma local. Sendo assim, migramos a chamada de API da **Sidebar** para a tela de _Escalação_ (como mostrado no diagrama a cima), já que ela fazia requisição de dados do usuário nativamente, otimizando a forma de carregar os dados dispensando chamadas repetidas e desnecessárias a API, migrando o armazenamento e a coleta dos dados não sensíveis para os cookies. Com isso o sistema foi otimizado tanto em desempenho quanto em código, sendo possível descartar partes redundantes.

## Diagrama de Caso de Uso
![CasoDeUso](https://i.imgur.com/sDpFose.png)

No _Cartolol_ existem dois tipos de usuários, sendo eles: Administradores e Usuários convencionais.
* **Administrador:** Gerencia o _Cartolol_ em si, tendo como funções: Gerenciar Mercado (abrir e fechar o mercado e passar rodadas), Gerenciar times e seus jogadores e seus respectivos pontos (adicionar, remover e editar informações).
* **Usuário convencional:** Tem como funções utilizar o _Cartolol_ em si, sendo criando ou entrando em sua conta, escalar jogadores, editar suas informações de usuário (foto e senha) e verificar o Ranking de pontuações de jogadores.

## Padrões de Projeto

O Projeto _Cartolol_ é composto por dois projetos separados: um projeto Next.js para criar uma API completa com recursos: _login_, _cadastro_ e _atualização de perfil_  e outro projeto React + Node.js para criar a parte visual do site. Esses projetos se comunicam por meio de chamadas de API, em que o projeto React + Node.js consome os serviços fornecidos pelo projeto Next.js. 

O padrão de projeto aplicado nessa arquitetura é o Cliente-Servidor. Nesse padrão, o projeto Next.js atua como um servidor que oferece a funcionalidade da API, enquanto o projeto React + Node.js atua como um cliente que consome essa API para obter os dados necessários para exibir no site. Além disso, o projeto segue uma arquitetura de camadas. No projeto da API, as funcionalidades são organizadas em diferentes camadas, como autenticação, validação de dados, acesso ao banco de dados e lógica de negócios. Já no projeto React + Node.js (frontend), a camada de apresentação cuida da renderização da interface do usuário e da interação com a API para buscar e enviar dados. Além disso, o Next.js possui uma estrutura de diretórios padrão que organiza os diferentes componentes e recursos da aplicação. Normalmente, os endpoints da API são definidos em um diretório específico, como "/pages/api/get_user_info.ts", onde cada arquivo representa um endpoint ou um grupo de endpoints relacionados.
