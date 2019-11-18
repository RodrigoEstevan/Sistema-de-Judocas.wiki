<h3>● Modelo de Casos de Uso & Especificação</h3>

<img src="https://github.com/RodrigoEstevan/Sistema-de-Judocas/blob/master/documentos/Diagrama%20de%20Casos%20de%20Uso.PNG?raw=true">

<p>[Interações entre secretário e sistema] - No diagrama de casos de uso acima foram inseridos muitos "include" onde deveriam ser inseridos "Extend", como pro exemplo, ao atualizar um aluno o mesmo deve ser buscado em seguida, ou toda vês que um aluno for buscado obrigatoriamente ele deve ser atualizado.</p>

<p>[Interações entre professor, aluno e secretário] - No diagrama não existe uma interação onde os atores professor e aluno informam dados ao secretário.</p>

<h3>● Modelo de Domínio</h3>

<img src="https://github.com/RodrigoEstevan/Sistema-de-Judocas/blob/master/documentos/DiagramasJude/diagrama%20dominio.png?raw=true">

<p>A classe "Cor faixa" deveria ser um atributo da classe "Faixa" e não uma agregação. E a classe "RG" também deveria ser um atributo da classe filiado. O mesmo vale para a classe endereço.</p>

<!-- uma estrutura de repositório coerente
controle de issues
teste de unidade com JUnit (ou um xUnit de sua preferência) -->

<h3>● Especificação de Teste de Sistema</h3>

<!-- pelo menos, teste de casos de uso
tudo em wiki -->