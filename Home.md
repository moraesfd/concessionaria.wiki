# Bem Vindo

Este projeto é um trabalho da disciplina de Engenharia de Software, desenvolvido no curso de Ciência da Computação da universidade PUC-MG.
O projeto tem como objetivo desenvolver um sistema computacional capaz de suprir algumas necessidades e oferecer ferramentas que atenda aos requisitos de uma concessionária.
Para o gerenciamento de versão do projeto recomendamos utilizar o software GitKraken.

#Padrão de Diretórios

A seguir será a apresentada de forma mais explicativa a disposição dos diretórios do projeto.

##1 Requisitos
É um diretório que contém a documentação mais essencial do projeto, as funcionalidades mínimas que este deve ofertar e como através de casos de uso e diagramas. Aqui é possível consultar e tirar dúvidas referentes ao que há de mais primitivo (mas não menos importante) no projeto.

##2 Análise
Este diretório conta com uma documentação um pouco mais técnica em relação ao projeto como por exemplo, como se dá a comunicação entre alguns métodos do sistema e complementa a documentação do diretório 1 Requisitos.

##3 Projeto
Neste diretório também é possível encontrar documentação do projeto como por exemplo, diagrama de classes e a arquitetura (MVC) do projeto. Esta também é uma documentação complementar as anteriores.

##4 Implementação
Contém os arquivos de configuração do projeto e o código fonte do mesmo. Isto é, este diretório possui o projeto em si. O projeto foi todo desenvolvido em java através da IDE Eclipse.

##5 Grupo
Diretório responsável apenas por arquivar um documento contendo os integrantes da equipe de desenvolvimento.

#Integração Contínua

## GitKraken

Realize o download e instalação do programa, as orientações mais detalhadas para a instalação e configuração do GitKraken são fornecidas pela própria aplicação.

```
https://www.gitkraken.com/
```

## Pull

Para clonar o projeto você pode utilizar a linha de comando:

```
$ git clone https://trabalhoes@bitbucket.org/trabalhoes/concessionaria.git/
```

Ou a função "Pull" no GitKraken

## Push

Para realizar a operação que sincroniza o repositório remoto com o seu repositório local, você pode utilizar a função "Push" no gitKraken.

```
$ git remote add git clone https://trabalhoes@bitbucket.org/trabalhoes/concessionaria.git/
```

## Jenkins

Jenkins é um serviço que oferece a possibilidade de "build" automático para nossa aplicação. Com ele é possível gerar uma versão executável do programa além de rodar testes em cima do mesmo.
No caso do nosso desenvolvimento ele está configurado para ser chamado toda vez que uma alteração no repositório remoto (GitHub) ocorrer, logo, a cada commit e push um novo executável (.jar) do programa será construído.

#Boas Práticas
Aqui estão algumas atitudes que esperamos dos membros da equipe para que o desenvolvimento mantenha o mesmo ritimo e padrão de qualidade.

##Repositório

Sempre lembre-se de realizar o "pull" antes de iniciar as atividades. Lembre-se de realizar "commits" com mensagens curtas e explicativas durante o desenvolvimento. E por fim de realizar o "push" ao final do desenvolvimento. Assim garantimos que todos estão trabalhando com o mesmo código além de estar atualizado.
Em hipótese alguma desenvolva em cima da mesma região do projeto que outro desenvolvedor, isso pode causar conflitos no momento da integração.

##Testes

É altamente recomendado que testes sejam realizados após o desenvolvimento de uma funcionalidade. Podem paracer de pouco ajuda em alguns casos, mas estes testes garantem uma confiabilidade maior no produto gerado. Para isso, basta dar um "run" com o JUnit e em caso positivo você será notificado com a cor verde, indicando que os teste foram concluídos com sucesso; Em casos de falha você será notificado com a cor vermelha. Já há algumas classes de testes implementadas, mas pode ser que novas classes necessitem ser implementadas.

##Código

Procure comentar o código nas partes importantes, dar nomes claros aos métodos, variáveis, classes, etc. E também manter o padrão e a estrutura contida nos outros arquivos de código, pois isso facilita o entedimento por outros integrantes do projeto como a entrada de novos membros.
