# 1. Introdução

## 1.1 Finalidade
Este documento possui como finalidade a elucidação de questões relacionadas ao controle do fluxo de chaves dos laboratórios do IFPI Campus Angical.   

## 1.2 Escope 
  Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
# 2. Visão dos Casos de Uso 
|Ator | Descriçao |
| :---         |     :---:      |  
|Segurança| O segurança irá ter controle da entrada e saída das chaves.    | 
| Aluno   |O aluno irá ter facilidade para ter acesso as chaves.      | 
| Responsável| O monitor irá ter a segurança em que a chaves não serão perdidas.| 
|Zelador| O zelador irá poder limpar o ambiente sem atrasos |

##  2.1 atores de casos de uso 

## 2.2 Descrições de Casos de Uso 
 |Ator|Descrição  | 
| :---         |     :---:      |          
|UC01 - Controle das chaves| Acessar quem pegou.      | 
| UC02 - Limpeza dos laboratórios  | Não ter atraso para limpar.     |
|UC03 - Devolução   |Entrega das chaves com segurança.  |


# 3. Visao lógica
## 3.1 Classe 

EDITAR AINDA 
## 3.2 Colaboração entre classes  
 • O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.
## 3.2.1 Cartao  CRC 
 classe posse  
   |Responsabilidade|Colaboração|
| --- | --- |
| cadastrar |  colaboradora:usuario,chave e autorização. coloboração:consultar usúario,consultar chave,chave disponivel,autorização da  chave.|
| Em aberto | colaboradora:usúario,chave coloboração:retormar usúario,Retornar chave. |
| Retirar | notificar(). |
|Transferir| Colaboradora: usuário colaboração: consultar usuario,retirar,cadastrar.|
| Pesquisar | Colaboradora: chave  Colaboração: consultar usuário, retornar usúario,retomar chave. 

# 3.2.2 logica das responsabilidade 
Classe: Posse

**Responsabilidade**: cadastrar() - Cadastrar a posse de uma chave para um usuário.

*  Criar um objeto usuário com os dados repassados.
*  Criar um objeto chave com os dados
repassados.
*  Verificar se o usuário existe.
*  Verificar se a chave existe.
*  Verificar se a chave está disponível.
*  Verificar se a autorização do usuário para a posse da chave.

**Responsabilidade:** Em aberto() - Cadastrar a posse de uma chave para um usuário.

*  Verificar as posses sem data de devolução.
*  Criar uma listas de posse em aberto.
*  Exibir os dados da chaves e usuários das lista de posses em aberto.

