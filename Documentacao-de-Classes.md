# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.
# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.
# 3. Catálogo de Classes


 | Classe  |   Descrição |  Atributos Principais |
 | --- | --- | --- |
 | Pessoa   |   Superclasse abstrata que representa qualquer pessoa que interage com o sistema. | Nome, email, telefone,cpf|
 | Aluno   |    Subclasse de Pessoa. Representa o estudante que cometeu a infração. 	|  matricula, turma |
 |Advertencia| Subclasse abstrata.Representa a advertencia para o estudante. | codigo,descricao|



# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo 	|Tipo |	Descrição 	|Regras/Restrições|
|---|---|---|---|---|
|Pessoa|Nome 	|String(100) |Nome completo da pessoa.	| 	Obrigatório|
||email | String(100) 	|Email para login e notificações.| 	Obrigatório,Único|
|Aluno|matricula 	|String(50)	| Matrícula única do aluno.	| 	Chave primária|
|Advertencia| codigo | int(6) | Codigo unico da advertencia |Obrigatorio,deletado depois de um tempo
| |descricao | string(200)|Descricao da advertencia que o estudante levou |Obrigatorio |
				
