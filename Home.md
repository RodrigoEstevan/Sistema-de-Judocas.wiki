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

<h4>Caso de Uso - E2 - Buscar Aluno</h4>

<p>● Fluxo de Eventos, 3.O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno;</p>
<p>O dados para a pesquisa dos alunos não possuem campos definidos como; nome, número de filiação ou RG, sendo assim quais informações são necessárias para encontrar um aluno?</p>

<h4>Caso de Uso - E3 - Atualizar Aluno</h4>

<p>● Fluxo Alternativo;</p>
<p>Entre os fluxos "3.a.6" e "6.a" deveria existir o fluxo retornando ao passo 1, pois após identificar o aluno o secretário deve voltar a tela de Atualizar Aluno para dar continuidade no processo.</p>

<h4>Caso de Uso - E4 - Adicionar Professor</h4>

<p>● Fluxo de Eventos;</p>
<p>Não existe um evento em que o professor fornece os dados para que o secretário realize o cadastros.</p>

<h4>Caso de Uso - E5 - Buscar Professor</h4>

<p>● Fluxo de Eventos, 3.O Secretário fornece ao sistema os dados que ele já sabe sobre o professor;</p>
<p>O dados para a pesquisa dos professores não possuem campos definidos como; nome, número de filiação ou RG, sendo assim quais informações são necessárias para encontrar um professor?</p>

<h4>Caso de Uso - E6 - Atualizar Professor</h4>

<p>● Fluxo Alternativo;</p>
<p>Entre os fluxos "3.a.6" e "6.a" deveria existir o fluxo retornando ao passo 1, pois após identificar o professor o secretário deve voltar a tela de Atualizar Professor para dar continuidade no processo.</p>

<h4>Caso de Uso - E8 - Buscar Entidade</h4>

<p>● Fluxo de Eventos, 3.O Secretário fornece ao sistema os dados que ele já sabe sobre a Entidade;</p>
<p>O dados para a pesquisa das entidades não possuem campos definidos como; nome, número de cadastro, sendo assim quais informações são necessárias para encontrar uma entidade?</p>

<h4>Caso de Uso - E9 - Atualizar Entidade</h4>

<p>● Fluxo Alternativo;</p>
<p>Entre os fluxos "3.a.6" e "6.a" deveria existir o fluxo retornando ao passo 1, pois após identificar a entidade o secretário deve voltar a tela de Atualizar Entidade para dar continuidade no processo.</p>

<!-- pelo menos, teste de casos de uso
tudo em wiki -->