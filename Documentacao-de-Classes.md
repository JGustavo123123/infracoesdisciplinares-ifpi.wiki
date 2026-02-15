# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.
# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.
# 3. Catálogo de Classes


 | Classe  |   Descrição |  Atributos Principais |
 | --- | --- | --- |
 | Pessoa   |   Superclasse abstrata que representa qualquer pessoa que interage com o sistema. | Nome, email, telefone,dataNasc,matricula|
 | Aluno   |    Subclasse de Pessoa. Representa o estudante que cometeu a infração. 	|  
|Responsavel|Subclasse de Aluno. Representa o Aluno se o mesmo tiver menos de 18 anos||curso,situacaoMatricula,situacaoDisciplinar |
 | Coordenador|   Subclasse de Pessoa que representa qualquer quem acata a infração pelo professor. | curso|
 | Professor|   Subclasse de Pessoa. Representa quem vai denunciar a  infração.||
 | Turma|   Classe abstrata que representa o lugar aonde o professor leciona aula |idTurma,anoSemestre|
| Disciplina|   Classe abstrata que representa todas as disciplinas que o professor pode possuir|nome|
| Infracao|  Classe abstrata que representa a infracao que o aluno recebe. | idInfracao,dataHora,descricao,gravidade|
| Defesa|  Classe abstrata que representa a defesa do aluno com relação á infração | idDefesa,diaHora,argumentação,anexo|
| BancaJulgadora|   Superclasse abstrata que representa quem acata a defesa do aluno e julga a sentença final. |idBanca,decisaoFinal,dataFormacao|





# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo 	|Tipo |	Descrição 	|Regras/Restrições|
|---|---|---|---|---|
|Pessoa|Nome 	|String(100) |Nome completo da pessoa.	| 	Obrigatório|
||nome| String(100) 	|nome | 	Obrigatório|
||email | String(100) 	|Email para login e notificações.| 	Obrigatório,Único|
||dataNasci| Date 	|Data de nascimento.Serve para ver se o aluno é de menor ou não| 	Obrigatório|
||matricula | String(100) 	|Identificador único para entrar no sistema| 	Chave Primaria|
||telefone | String(100) 	|Número de telefone para receber avisos| 	Obrigatório|
|Aluno|situacaoMatricula | String(100) 	|O aluno está em atividade,afastado  ou expulso| 	Obrigatório|
||situacaoDisciplinar | String(100) 	|representa o grau disciplinar podendo ser  com advertencia oral,suspensão ou cancelamento da matrícula| 	Obrigatorio|
||curso | String(100) 	|curso a qual está acossiado(ADS,Administração,Física,Informática,Alimentos,Matemática)|Obrigatorio|
|Responsável|||||
|Coordenador| curso | String(100) | Curso a qual ele está responsavel(ADS,Administração,Física,Informática,Alimentos,Matemática) |Obrigatorio|
|Professor | | | | |
|Infracao|idInfracao | int(10)|Identificador Unico da Infração |Chave Primária |
||dataInfracao | DateTime|Dia,mês e hora a qual foi relatada a infração  |Obrigatório |
||local | string(200)|Localidade aonde ocorreu a infração |Obrigatório |
||descricao | string(200)|Descricao  da Infração |Obrigatório |
||gravidade | string(200)| Gravidade da Infração(leve,medio,grave) |Obrigatório|
|Defesa|idDefesa| int(10)|Identificador único da Defesa |Chave Primária |
||diaHora | DateTime| Dia ,mês e  hora que você mandou a defesa |Obrigatório|
||anexo | string(200)|PDFs,Links,fotos para provar seu ponto |Opcional |
||argumentação | string(200)|Texto para colocar para provar sua inocência |Obrigatório |
|Bancajulgadora|idBanca | int(10)|Identificador Unico da banca  |Chave Primária |
||dataFormacao | DateTime|Dia e mês a qual foiu formada a banca |Obrigatório |
||decisaoFinal | string(200)|Decisão final que a banca toma após analisar suas defesar e acatar todso os fatos |Obrigatório |
