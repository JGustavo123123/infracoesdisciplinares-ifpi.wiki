# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.
# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.
# 3. Catálogo de Classes


 | Classe  |   Descrição |  Atributos Principais |

 | --- | --- | --- |


 | Pessoa   |   Superclasse abstrata que representa qualquer pessoa que interage com o sistema. |Nome, email, telefone,cpf
            


 Aluno   |    Subclasse de Pessoa. Representa o estudante que cometeu a infração. 	|  matricula, turma



# 4. Dicionário de Dados