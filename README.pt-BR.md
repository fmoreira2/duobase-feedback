# Duobase — SQL Server & PostgreSQL

*[Read in English](https://marketplace.visualstudio.com/items?itemName=duobase.duobase)*

Conecte a **SQL Server** e **PostgreSQL** sem sair do VS Code. Escreva SQL com autocomplete que conhece o seu banco, veja o resultado em um grid, navegue pelos relacionamentos, edite os dados com segurança e peça consultas ao **Claude Code**, que abre o resultado direto no grid.

## Primeiros passos

1. **Conecte.** Clique no ícone **Duobase** na barra lateral e em **Nova conexão**. Preencha os dados, clique em **Testar conexão** e depois em **Salvar**.
2. **Consulte.** Na conexão ou no banco, clique em **Nova consulta**. Escreva o SQL e pressione **Ctrl+Enter** (⌘+Enter no Mac) para rodar a instrução onde está o cursor; **Alt+Enter** (⌥+Enter) e **Ctrl+F5** fazem o mesmo, e **▶ Executar** aparece acima de cada instrução. Para rodar o editor inteiro, use **F5**. Com seleção, todos rodam só o trecho selecionado.
3. **Navegue.** No grid, os valores de chave estrangeira aparecem como link: clique para abrir o registro relacionado. Pelo botão **Relacionamentos** (ou pelo clique direito), veja os registros de outras tabelas que apontam para a linha. A trilha no topo do grid leva de volta.
4. **Edite.** Dê duplo clique (ou Enter) numa célula para editar. As alterações ficam destacadas até você escolher:
   - **Gerar script**: abre o `INSERT`/`UPDATE`/`DELETE` em um editor, para revisar ou guardar;
   - **Executar alterações**: mostra o script e, depois da sua confirmação, grava tudo em uma única transação.
5. **Exporte.** O botão **Exportar** salva o resultado em **CSV**, **Excel (.xlsx)**, **JSON** ou como script de **INSERT** (.sql). O script só é salvo, nunca executado, e roda em uma transação: se um INSERT falhar, nenhum é gravado. Colunas calculadas e identity do SQL Server ficam de fora, e em consultas livres o Duobase pergunta a tabela de destino.

## Recursos desta versão

### Conexões

- **PostgreSQL** e **SQL Server**, com SSL/TLS opcional.
- Autenticação no SQL Server:
  - login do SQL Server;
  - **Windows NTLM**: domínio, usuário e senha;
  - **Windows integrado**: conta logada, sem senha. Exige o ODBC Driver for SQL Server;
  - **Microsoft Entra ID pela conta do VS Code**;
  - **Entra ID com usuário e senha**.
- **Marcador de produção**: a conexão ganha um ícone vermelho com um ponto amarelo de alerta, e todo comando que altera dados ou estrutura pede confirmação.
- Senhas guardadas no **cofre de segredos do VS Code**, nunca em arquivos de configuração.

### Explorador

Mostra a árvore conexões → bancos → esquemas → tabelas e views → colunas, com ícones coloridos para cada tipo de item e chaves primárias (chave dourada) e estrangeiras (elo ciano) identificadas. Em cada tabela, você pode abrir os dados, gerar um `SELECT` ou começar uma nova consulta.

Cada esquema também agrupa **procedures, funções e sequences**, e cada tabela ou view mostra seus **índices e triggers**. Nesses objetos e nas views, **Ver DDL** abre a definição em um novo editor, sem executar nada, e **Copiar DDL** a envia para a área de transferência. No PostgreSQL, essa listagem exige a versão 11 ou superior. No SQL Server, objetos criptografados ou sem a permissão `VIEW DEFINITION` não têm DDL disponível.

### Diagrama ER

Clique com o botão direito em um esquema e escolha **Ver diagrama ER** para desenhar todas as tabelas e views dele, com colunas, tipos, chaves primárias (PK), estrangeiras (FK) e as ligações entre elas. Colunas `NOT NULL` trazem `*` depois do tipo. Tabelas de outros esquemas ligadas por FK aparecem tracejadas, só com as colunas da ligação. Em uma tabela ou view, o mesmo comando abre o diagrama centrado nela e nas vizinhas diretas.

Arraste o fundo para mover o desenho, use a roda do mouse para o zoom e arraste uma tabela para mudá-la de lugar. **Ajustar à tela** enquadra tudo, e **Reorganizar** recalcula as posições. Clique em uma tabela para destacar as ligações dela; **Expandir vizinhas** acrescenta as tabelas ligadas à selecionada, e **Mostrar todas** traz o esquema inteiro. O duplo clique abre os dados da tabela no grid. **Exportar SVG** e **Exportar PNG** salvam o desenho com as cores do tema atual.

Em esquemas com mais de 150 tabelas e views, o Duobase pergunta se desenha todas ou só as que você escolher.

### Comparar esquemas

Clique com o botão direito em um esquema e escolha **Comparar esquema com…**, ou use o comando na paleta. O esquema escolhido é a **origem**, o modelo; em seguida você escolhe o **destino**, que pode estar em outra conexão do mesmo tipo de banco, em outro banco ou ser outro esquema.

O Duobase compara tabelas, colunas (tipo, `NULL`, `DEFAULT`, identity e colunas calculadas), chaves primárias, `UNIQUE`, `CHECK` e chaves estrangeiras, além do DDL de views, procedures, funções, triggers, índices e sequences. Nomes gerados pelo banco, como `PK__cliente__3213E83F` no SQL Server, não contam como diferença.

O resultado é um script que deixa o destino igual à origem. Ele abre num editor ligado ao destino, com a lista de diferenças no topo, e **nunca é executado sozinho**. Remover tabelas, colunas e sequences apaga dados, por isso esses comandos vêm comentados. Mudanças de tipo e de `NOT NULL` trazem um aviso. Identity e colunas calculadas diferentes ficam só como aviso para revisar. No SQL Server, cada comando vem num lote separado por `GO`; execute um por vez, selecionando o comando, ou rode o script no sqlcmd ou no SSMS.

### Comparar dados

Clique com o botão direito em uma tabela e escolha **Comparar dados com…**, ou use o comando na paleta. A tabela escolhida é a **origem**, o modelo; em seguida você escolhe a tabela de **destino**, que pode estar em outra conexão do mesmo tipo de banco, em outro banco ou em outro esquema.

As linhas são casadas pela chave primária, que precisa ser a mesma nas duas tabelas. Só as colunas presentes nos dois lados são comparadas; colunas calculadas ficam de fora. As tabelas são lidas em páginas ordenadas pela chave, sem carregar tudo na memória, e a leitura pode ser cancelada. Em testes locais, comparar duas tabelas de 1 milhão de linhas levou cerca de 17 s no PostgreSQL e 33 s no SQL Server.

O resultado é um script com o resumo no topo: linhas iguais, só na origem, só no destino e diferentes, com exemplos. Ele traz `DELETE`, `UPDATE` e `INSERT` numa transação, para que um erro não deixe o destino pela metade. O script abre num editor ligado ao destino e **nunca é executado sozinho**. Colunas identity recebem os valores da origem (`IDENTITY_INSERT` no SQL Server, `OVERRIDING SYSTEM VALUE` no PostgreSQL). O limite de linhas por tabela é `duobase.dataCompare.maxRows`. Acima de 100.000 diferenças, o Duobase mostra só as contagens e não gera o script.

### Criar e alterar tabelas

Clique com o botão direito em um esquema e escolha **Nova tabela**, ou em uma tabela e escolha **Editar estrutura da tabela**. A tela mostra as colunas (nome, tipo, nulo, default e identity), a chave primária, as chaves estrangeiras (inclusive para a própria tabela, com as ações ao excluir e ao atualizar) e os índices. A prévia do script é atualizada a cada mudança.

**Abrir script** abre o `CREATE TABLE` ou os `ALTER TABLE` em um editor ligado à conexão, dentro de uma transação, **sem executar**. Ao renomear uma coluna, a chave primária, as FKs e os índices acompanham o nome novo. Remover coluna, trocar o tipo por um que pode perder dados e passar uma coluna a `NOT NULL` aparecem como aviso na tela e como comentário `-- ATENÇÃO` no script. No SQL Server, o default, o índice e a chave que dependem de uma coluna com tipo trocado são removidos e recriados.

Colunas calculadas, `UNIQUE`, `CHECK` e índices com expressão, filtro, `INCLUDE` ou coluna `DESC` são mostrados, mas não editados. A tela recusa as mudanças que o banco recusaria por causa deles, como trocar o tipo de uma coluna usada por um `CHECK` no SQL Server. Também ficam de fora: trocar o schema, mudar a ordem das colunas de uma tabela existente e ligar ou desligar identity em uma coluna existente.

### Plano de execução

No editor SQL, **Ver plano de execução** (botão na barra do editor ou menu de contexto) mostra o plano estimado da seleção ou da instrução sob o cursor. A árvore destaca as operações mais caras, e cada uma traz linhas estimadas, filtros e condições. No SQL Server, os índices sugeridos aparecem como aviso e nunca são criados.

A consulta não é executada, mesmo em `INSERT`, `UPDATE`, `DELETE` e `MERGE`. Por isso, o plano não traz tempos nem linhas reais. No SQL Server, o usuário precisa da permissão `SHOWPLAN`.

### Monitor de sessões

No explorador, clique com o botão direito numa conexão e escolha **Monitor de sessões** (ou use o comando de mesmo nome). O painel lista as sessões do servidor, de todos os bancos, e mostra quem bloqueia quem.

- Por padrão, aparecem as sessões executando algo, em transação ou envolvidas em bloqueio. **Mostrar ociosas** inclui as demais, e o campo de filtro procura em usuário, banco, aplicação, host, espera, consulta e número da sessão.
- A sessão que origina a fila de bloqueio fica no topo, em vermelho; as que esperam ficam em amarelo, com a sessão que esperam.
- Ao selecionar uma sessão, aparecem a consulta completa e os detalhes, com **Copiar consulta**, **Cancelar consulta** (só no PostgreSQL; a sessão continua aberta) e **Encerrar sessão** (a transação aberta dela é desfeita). As duas ações pedem confirmação, com aviso extra em conexões de produção.
- **Atualizar** lê de novo; **Atualizar a cada 5 s** só roda com o painel visível.
- Para ver as sessões de outros usuários, o login precisa de `VIEW SERVER STATE` no SQL Server ou de `pg_read_all_stats` no PostgreSQL. Sem isso, o painel avisa e mostra só as próprias sessões. Encerrar sessões de outros exige `ALTER ANY CONNECTION` (SQL Server) ou `pg_signal_backend` (PostgreSQL).
- No SQL Server, uma sessão parada mostra o último comando que ela executou, que pode não ser o que abriu a transação.

### Importar CSV e Excel

Clique com o botão direito em uma tabela e escolha **Importar CSV ou Excel** para carregar um `.csv`, `.tsv`, `.txt` ou `.xlsx`. A prévia detecta o separador, liga as colunas de mesmo nome e permite ajustar o destino de cada coluna, tratar vazio como `NULL` e ler números como `1.234,56`.

Todas as linhas são validadas antes de gravar, e os problemas aparecem com o número da linha. A importação pede confirmação e roda em uma única transação: se uma linha falhar, nenhuma é gravada. Ela só adiciona linhas, sem atualizar as existentes. Colunas identity e calculadas ficam de fora. Os limites são 100 MB e 200.000 linhas. No Excel, fórmulas entram pelo último valor calculado, e abas ocultas não aparecem.

### Gerar dados falsos

Clique com o botão direito em uma tabela e escolha **Gerar dados falsos**. A prévia escolhe um gerador para cada coluna pelo nome e pelo tipo, com dados em português do Brasil: nome, empresa, produto, e-mail, telefone, CPF e CNPJ com dígitos válidos, CEP, logradouro, bairro, cidade, UF, datas, números, UUID e JSON. Cada gerador pode ser trocado e ajustado (intervalo, lista de valores, valor fixo, percentual de `NULL`), e as primeiras linhas aparecem na hora.

Colunas identity e calculadas ficam com o banco. `CHECK` de lista de valores e `ISJSON` definem o gerador, e colunas `UNIQUE` não repetem valores no script. FKs usam valores que já existem na tabela referenciada; se ela estiver vazia, a geração avisa em vez de inventar valores. Chaves primárias sem identity continuam do maior valor atual. A mesma semente gera os mesmos dados. **Gerar script** abre, sem executar, um `INSERT` numa transação (até 10.000 linhas), num editor ligado à conexão.

### Túnel SSH

No formulário da conexão, marque **Conectar por túnel SSH** e informe o servidor SSH, que pode ser um alias do `~/.ssh/config`. **Servidor** e **Porta** do banco passam a ser os endereços vistos a partir do servidor SSH, como `localhost`.

O Duobase usa o comando `ssh` do sistema, com suas chaves, agente, `ProxyJump` e `known_hosts`, e não guarda nenhum segredo de SSH. Ele não pede senha nem frase secreta: use uma chave sem frase ou carregada no agente. Um servidor desconhecido é recusado, então conecte uma vez pelo terminal para conferir e aceitar a chave. Com TLS, o certificado do banco continua sendo validado pelo nome real do servidor. O redirecionamento do Azure SQL não passa pelo túnel.

### Arquivos recentes

O painel **Arquivos recentes**, abaixo das conexões, lista os últimos 30 arquivos `.sql` usados, com pasta, última conexão e base, e há quanto tempo foram abertos. Clicar em um item abre o arquivo na janela atual, sem executar nada e sem trocar a conexão do editor. A lista fica salva apenas neste computador.

### Histórico e consultas salvas

- **Histórico de consultas**: guarda as últimas 200 execuções com conexão, base, situação e duração. O mesmo SQL na mesma conexão e base não se repete. Use a lupa do painel para buscar.
- **Consultas salvas**: clique com o botão direito no editor e escolha **Salvar consulta** para guardar a seleção ou o editor inteiro com um nome. Também dá para salvar pelo marcador de um item do histórico.
- Clicar em um item abre o SQL em um editor novo, ligado à conexão e à base dele, **sem executar**.
- Os resultados nunca são guardados. O SQL fica só neste computador, sem criptografia e como foi escrito, inclusive valores em `WHERE`. Comandos que parecem conter senha e SQL com mais de 10.000 caracteres ficam fora do histórico. Para não guardar nada, desligue `duobase.history.enabled`.

### Editor SQL

- **Autocomplete que entende o contexto da instrução:**
  - tabelas depois de `FROM`, `UPDATE` e `INTO`;
  - colunas e funções depois de `SELECT`, `WHERE`, `ON`, `SET` e `ORDER BY`;
  - colunas pelo apelido da tabela (`p.`).
- **JOIN pronto**: depois de `JOIN`, sugere a junção completa deduzida das chaves estrangeiras, como `pedido p ON p.cliente_id = c.id`.
- **INSERT**: sugere as colunas na ordem da tabela e monta o `VALUES (…)` com um campo por coluna. Mostra a qual coluna cada posição corresponde e sugere valores pelo tipo.
- **WHERE**: depois da coluna, sugere só os operadores que fazem sentido para o tipo dela (`LIKE` em texto, `BETWEEN` em números e datas, `IS NULL` em colunas que aceitam nulo).
- **UPDATE … SET**: sugere só as colunas alteráveis e já abre os valores sugeridos pelo tipo.
- **Snippets** de cada banco, também em arquivos sem conexão (aí aparecem os dos dois bancos, identificados):
  - consultas: `sel`, `selc`, `seld`, `selg`, `selj`, `sellj`, `page`, `dup`, `cte`, `cols`;
  - expressões, sugeridas também no meio da instrução: `case`, `exists`, `rownum`, `sumover`;
  - dados: `ins`, `insel`, `upd`, `del`, `upsert` (`MERGE` / `ON CONFLICT`), `tran`, `updout` (SQL Server), `updret` (PostgreSQL);
  - estrutura: `ct`, `addcol`, `fk`, `ci`, `view`;
  - SQL Server: `decl`, `ifex`, `temp`, `proc`, `stats`; PostgreSQL: `do`, `func`, `explain`.
- **Snippets próprios** na configuração `duobase.snippets`; um prefixo igual ao de um nativo o substitui:

  ```json
  "duobase.snippets": [
    { "prefix": "ativos", "description": "Clientes ativos", "database": "postgres",
      "body": ["SELECT *", "FROM cliente", "WHERE ativo AND ${1:condição}"] }
  ]
  ```
- **▶ Executar acima de cada instrução**: em editores ligados a uma conexão, cada instrução (separada por `;`, linha em branco ou `GO`) ganha um botão que executa só ela no grid, com a mesma confirmação de produção do Alt+Enter. `;`, linhas em branco e `GO` dentro de strings, comentários, identificadores entre aspas/colchetes e blocos `$$` não separam instruções, e trechos só com comentário não ganham botão. Desligue em `duobase.codeLens.enabled`.
- **Barra de status** com a conexão do editor; clique nela para trocar.
- **Formatador SQL** em *Formatar Documento* (Shift+Alt+F / ⇧⌥F) e *Formatar Seleção*: uma cláusula por linha, colunas uma por linha com a vírgula no início, JOINs recuados sob o `FROM`, `AND`/`OR` em linhas próprias, subconsultas e CTEs em blocos e `CASE` longo quebrado por `WHEN`:

  ```sql
  SELECT
        c.id
      , c.nome
      , SUM(p.total) AS total
  FROM cliente AS c
      INNER JOIN pedido AS p
          ON p.cliente_id = c.id
  WHERE c.ativo = 1
      AND p.total > 100
  GROUP BY
        c.id
      , c.nome
  ORDER BY total DESC;
  ```

  - segue o banco da conexão do editor (`[colchetes]`, `TOP` e `GO` no SQL Server; `"aspas"`, `LIMIT`, `::` e `$$` no PostgreSQL); sem conexão, deduz pelo texto;
  - strings, comentários, identificadores entre aspas/colchetes e blocos `$$` nunca são alterados. O resultado é conferido com o original e, se algo mudasse, nada é alterado;
  - instruções que não são consultas (`DECLARE`, `IF`, `CREATE PROCEDURE`…) mantêm suas quebras de linha e ganham recuo por `BEGIN`/`END`;
  - o recuo segue o do editor; a caixa das palavras-chave vem de `duobase.format.keywordCase`.
- **Formatação automática**: o Duobase é o formatador padrão de SQL e formata ao salvar e ao colar. Ao digitar espaço, Enter, `(`, `,` ou `;`, a palavra-chave anterior já muda de caixa (`select` → `SELECT`), fora de strings e comentários. Sugestões por palavras do arquivo ficam desligadas em SQL. Para mudar, altere `editor.formatOnSave`, `editor.formatOnPaste` ou `editor.formatOnType` em `[sql]`.
- **Duobase: Ajustar o editor SQL**: grava esses ajustes nas suas configurações de usuário, por cima do que outra extensão ou configuração tenha definido. Também desliga os sublinhados e sugestões da extensão SQL Server (mssql), o CodeLens e o destaque do SQLTools e a verificação ortográfica do Code Spell Checker em SQL, se estiverem instalados. Antes de gravar, mostra a lista do que muda. Ao abrir um editor SQL com algo pendente, o Duobase oferece o ajuste.

### Transação manual

Por padrão, cada execução é gravada na hora (auto-commit). No **modo manual**, nada é gravado até o **Commit**. Ele vale por editor: alterne pelo item **Auto-commit / Manual** na barra de status ou pelo comando **Alternar modo de transação**.

- No modo manual, o editor ganha uma conexão só dele, e cada execução entra na mesma transação. A barra de status mostra **Transação aberta** enquanto houver algo à espera, e os botões **Commit** e **Rollback** aparecem no título do editor.
- Um erro desfaz só a execução que falhou e mantém o que veio antes. No PostgreSQL isso é feito com um savepoint. No SQL Server, alguns erros desfazem a transação inteira, e o Duobase avisa quando isso acontece.
- Conexão de produção pede confirmação antes do Commit.
- Ao fechar o editor, trocar a conexão dele ou voltar ao modo automático com uma transação aberta, o Duobase pergunta se deve gravar ou desfazer. Sem resposta, se a conexão cair ou o VS Code fechar, a transação é desfeita.
- O grid de um editor no modo manual é somente leitura e usa a mesma transação na paginação. Ele mostra o que ainda não foi gravado. Altere os dados por SQL no editor.
- No SQL Server, enquanto a transação estiver aberta, as linhas alteradas ficam bloqueadas, e outras conexões que as leem esperam o Commit ou o Rollback. Isso inclui o explorador e os grids de outros editores. Não deixe uma transação aberta por muito tempo.
- **No modo automático**, um script que abre uma transação com `BEGIN` e não a fecha é desfeito, com uma mensagem de erro. Nada desse script é gravado, e a conexão volta limpa ao pool. Para controlar a transação, use o modo manual.

### Grid de resultados

- Rolagem fluida mesmo com muitas linhas.
- **Ordenação do resultado inteiro**: clique no cabeçalho para alternar entre crescente, decrescente e sem ordem.
- **Filtro por coluna**: passe o mouse no cabeçalho e clique no funil, ou use **Filtrar por este valor** no botão direito. As condições mudam com o tipo da coluna (contém, igual, maior que, NULL…), e os filtros de colunas diferentes valem juntos.
  - Em tabelas, filtro e ordenação rodam no banco e valem para todas as linhas.
  - Em consultas livres, valem para as linhas já carregadas, sem executar o SQL de novo.
- **Resumo da seleção**: com várias linhas selecionadas, o rodapé mostra contagem e nulos da coluna ativa e, em colunas numéricas, soma, média, mínimo e máximo. O cálculo vale para as linhas selecionadas da página, inclui edições pendentes e ignora linhas marcadas para exclusão.
- Redimensionamento de colunas.
- Cópia de célula, de linha (TSV) ou em JSON.
- Uma aba por conjunto de resultados.
- **Paginação**: 1000 linhas por página por padrão, com botões de primeira, anterior, próxima e última página. Atalhos: Alt+Home, Alt+PageUp, Alt+PageDown e Alt+End. O campo **Linhas por página**, no rodapé, muda o tamanho só naquele grid.
- **Cancelar**: interrompe no servidor uma consulta demorada.

### Edição segura

- O `WHERE` dos comandos gerados usa sempre a chave primária. Tabelas sem chave primária ficam somente leitura.
- A edição vale para um `SELECT` sobre uma única tabela. No SQL Server, a tabela pode estar em outra base do mesmo servidor (`base.schema.tabela`); os comandos usam o nome completo. No PostgreSQL, ou em outro servidor, o resultado fica somente leitura.
- Os valores são validados e escapados de acordo com o tipo, e `NULL` é diferente de texto vazio.
- Ao gravar, cada comando precisa afetar exatamente uma linha. Se algum falhar, nada é gravado.
- **Delete** define NULL na célula. **+ Linha** insere e **− Excluir** remove linhas. **Duplicar** copia a linha selecionada sem a chave primária e sem as colunas geradas pelo banco.
- **Edição em lote**: selecione várias linhas com **Shift+clique** (intervalo), **Ctrl+clique** (⌘+clique no Mac) para marcar ou desmarcar linhas soltas, ou **Shift+↑/↓** no teclado. Vá até a coluna com ←/→ (a seleção de linhas continua), pressione **Enter** ou comece a digitar e confirme com Enter: o valor vai para essa coluna em todas as linhas selecionadas. Também dá para **colar** (Ctrl+V / ⌘+V, ou **Colar** no menu do botão direito): um valor vai para todas as linhas selecionadas, e uma coluna copiada do Excel vai uma linha por linha selecionada. **Delete** (ou **Definir NULL** no menu do botão direito) coloca NULL em todas. As linhas ficam destacadas como alterações pendentes, com a mesma validação de tipo, e só vão para o banco por **Gerar script** ou **Executar alterações**. Linhas marcadas para exclusão ficam de fora, e **Esc** desfaz a seleção.

O resultado é editável quando vem de um `SELECT` sobre uma única tabela, sem JOIN, UNION, GROUP BY ou subconsulta, e inclui a chave primária. Os dados abertos pelo explorador ou pela navegação entre relacionamentos sempre atendem a isso.

### Sugestões de SQL por IA

- Escreva um comentário, como `-- clientes com mais de 3 pedidos em 2025`, e pressione **Ctrl+Alt+I** (⌘+⌥+I). O Duobase gera o SQL usando as tabelas reais do banco.
- Enquanto você digita, a IA sugere a continuação em texto cinza; aceite com **Tab**.

A IA usa o modelo de linguagem já disponível no VS Code (por exemplo, o do GitHub Copilot), sem chave para configurar. Ela recebe só nomes e tipos de tabelas e colunas, **nunca os dados**.

## Usar com o Claude Code

Peça no [Claude Code](https://claude.com/claude-code) algo como *"mostra os clientes que não compram há 90 dias"* e veja o resultado no grid do Duobase. O Claude Code usa as conexões que você já cadastrou: consulta a estrutura do banco, escreve o SQL, abre num editor do Duobase e executa.

### Conectar (uma vez só)

1. No VS Code, abra a paleta de comandos (**Ctrl+Shift+P** ou **⌘+Shift+P**) e rode **Duobase: Conectar ao Claude Code**.
2. Escolha **Copiar comando** ou **Colar no terminal** e execute o comando `claude mcp add …` no terminal. Ele contém um token de acesso; não o compartilhe.
3. Confira se o `duobase` aparece como conectado:

   ```bash
   claude mcp list
   ```

4. Abra uma nova sessão do Claude Code.

### O que o Claude Code pode fazer

| Ferramenta | O que faz |
|---|---|
| `list_connections` | Lista as conexões do Duobase, sem senhas. |
| `describe_schema` | Lista tabelas e colunas, com os tipos. |
| `describe_table` | Detalha uma tabela: colunas, chave primária e relacionamentos. |
| `open_query_in_grid` | Abre o SQL num editor do Duobase, executa e mostra o resultado no grid. |
| `create_connection` | Cadastra uma conexão. Você confirma os dados e digita a senha no VS Code, e a conexão só é salva se o teste der certo. Se você demorar a responder, o Claude Code recebe "aguardando" e o cadastro continua aberto no VS Code. No SQL Server, usa login do SQL Server; outros modos de autenticação e túnel SSH ficam no formulário. |

### Privacidade e segurança

- **Os dados não vão para o Claude.** Depois de executar, ele recebe só os nomes das colunas e a quantidade de linhas. Os valores aparecem apenas no grid.
- **Alterações precisam da sua confirmação.** Antes de rodar qualquer comando que altera dados ou estrutura (INSERT, UPDATE, DELETE, DDL…), o VS Code mostra o SQL e pede sua confirmação.
- **As senhas continuam no VS Code.** O Claude Code conhece só o nome da conexão. Ao criar uma conexão, ele não pode enviar senha: você a digita no VS Code.
- **A conexão é local e protegida.** Ela fica disponível só no seu computador (`127.0.0.1`) e exige o token gerado pelo Duobase.

### Dicas

- Se você não disser a conexão, o Claude Code usa a do editor SQL ativo.
- O SQL do Claude abre sempre no mesmo editor. Você pode ajustá-lo e rodar de novo com F5 (o editor inteiro) ou Ctrl+Enter (a instrução sob o cursor).
- Com várias janelas do VS Code abertas, só uma atende o Claude Code; se ela for fechada, a próxima janela que você usar assume.
- Para desligar, desmarque a configuração `duobase.claudeCode.enabled` e rode:

  ```bash
  claude mcp remove duobase --scope user
  ```

## Atalhos

Os atalhos valem em arquivos SQL, exceto **Nova consulta** e **Abrir arquivo SQL**, que valem em qualquer lugar. Para trocar uma tecla, abra *Preferências: Atalhos de Teclado* e busque por `Duobase`.

| Ação | Windows/Linux | Mac |
|---|---|---|
| Executar consulta (seleção ou editor inteiro) | F5 | F5 |
| Executar a instrução sob o cursor (ou a seleção) | Ctrl+Enter, Alt+Enter ou Ctrl+F5 | ⌘+Enter, ⌥+Enter ou ⌃+F5 |
| Cancelar a execução em andamento | o mesmo atalho de executar | o mesmo atalho de executar |
| Sugerir SQL com IA | Ctrl+Alt+I | ⌘+⌥+I |
| Nova consulta | Ctrl+Alt+N | ⌘+⌥+N |
| Abrir arquivo SQL na janela atual | Ctrl+Alt+O | ⌘+⌥+O |
| Escolher a conexão do editor | Ctrl+Alt+K | ⌘+⌥+K |

O **F5** e o menu *Run > Start Debugging* também executam a consulta inteira quando o editor SQL está ativo, sem pedir para salvar o arquivo. As instruções são separadas por `;`, linha em branco ou `GO`.

## Configurações

| Configuração | Padrão | Descrição |
|---|---|---|
| `duobase.results.location` | below | Onde o grid de resultados abre: `below` (abaixo do editor), `beside` (ao lado) ou `active` (como aba no mesmo grupo). |
| `duobase.pageSize` | 1000 | Linhas por página no grid. Também pode ser alterado em cada grid, no rodapé. |
| `duobase.maxQueryRows` | 100000 | Máximo de linhas guardadas de uma consulta. O grid avisa quando o resultado é cortado. |
| `duobase.dataCompare.maxRows` | 1000000 | Máximo de linhas de cada tabela em **Comparar dados**. Acima disso, a comparação para. |
| `duobase.format.enabled` | true | Usa o formatador do Duobase em arquivos SQL. Desative para usar outro formatador. |
| `duobase.format.keywordCase` | upper | Caixa das palavras-chave ao formatar: `upper`, `lower` ou `preserve`. |
| `duobase.codeLens.enabled` | true | Mostra **▶ Executar** acima de cada instrução SQL em editores ligados a uma conexão. |
| `duobase.history.enabled` | true | Guarda as consultas executadas no histórico local, sem os resultados. |
| `duobase.ai.inlineSuggestions` | true | Sugestões de IA enquanto você digita. |
| `duobase.claudeCode.enabled` | false | Mantém a conexão com o Claude Code. É ligada pelo comando **Duobase: Conectar ao Claude Code**. |
| `duobase.claudeCode.port` | 47811 | Porta local usada pelo Claude Code. Se mudar, conecte de novo pelo comando. |
| `duobase.telemetry.enabled` | true | Envia dados anônimos de uso. Também segue `telemetry.telemetryLevel` do VS Code. |

## Feedback e telemetria

- Para relatar um problema ou sugerir um recurso, rode **Duobase: Enviar feedback ou relatar um problema** na paleta de comandos ou abra uma issue em [duobase-feedback](https://github.com/fmoreira2/duobase-feedback/issues).
- O Duobase envia dados anônimos de uso (quais comandos e recursos são usados, tipo de banco, modo de autenticação e faixas de tempo e de linhas). **Nunca** envia SQL, dados nem nomes de conexões, servidores, bancos ou tabelas. Ele segue a configuração `telemetry.telemetryLevel` do VS Code, e você também pode desligar só a dele em `duobase.telemetry.enabled`.
- A interface aparece em português quando o VS Code está em português (pacote de idioma pt-BR) e em inglês nos demais idiomas.

## Requisitos

- **VS Code** 1.95 ou mais recente.
- **Opcional:** uma extensão com modelo de linguagem, como o GitHub Copilot, para as sugestões por IA.
- **Opcional:** o [Claude Code](https://claude.com/claude-code) instalado, para pedir consultas a ele.
- **Opcional:** o ODBC Driver for SQL Server, só para a autenticação integrada do Windows.

## Limitações conhecidas

- Uma consulta muito grande guarda só as linhas até `duobase.maxQueryRows`, mas o banco ainda envia o resultado inteiro, porque interromper o comando poderia desfazer uma escrita. Para volumes maiores, filtre ou use `TOP`/`LIMIT`.
- Em consultas livres cortadas por `duobase.maxQueryRows`, filtro e ordenação valem só para as linhas carregadas. Para considerar todas, use `WHERE` e `ORDER BY`.
- A exportação de uma tabela leva a página exibida, com o filtro e a ordem aplicados.
- Colunas `IDENTITY` (SQL Server) e `GENERATED ALWAYS` (PostgreSQL) ficam somente leitura no grid; o banco gera os valores.
- `datetimeoffset` do SQL Server é exibido convertido para UTC.
- Entra ID com usuário e senha não funciona com contas que exigem MFA; prefira a conta do VS Code.
- O diagrama ER mostra só FKs declaradas no banco e não guarda a posição das tabelas ao fechar o painel. Esquemas muito grandes podem ficar lentos para desenhar.
- Comparar esquemas só funciona entre bancos do mesmo tipo. Permissões, comentários, collation, tabelas particionadas e outros tipos de índice (columnstore, XML, espaciais) ficam de fora. O script não sabe a dependência entre objetos: uma view que usa uma coluna alterada pode impedir a mudança, e views que usam outras views podem sair fora de ordem.
- Comparar dados exige a mesma chave primária nas duas tabelas e bancos do mesmo tipo. As chaves de texto são comparadas byte a byte, então, no SQL Server, `abc` e `ABC` contam como linhas diferentes mesmo em collation que não diferencia maiúsculas. Se os dados mudarem durante a leitura, o resultado pode ficar inconsistente.
- O formatador não quebra linhas longas por largura (listas de colunas do `INSERT` e argumentos de funções ficam numa linha) e não formata o corpo de funções do PostgreSQL entre `$$`.
