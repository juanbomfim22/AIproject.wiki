### [Eclipse IDE](http://www.eclipse.org/)
#### Importando um repositório clonado
Uma vez que o clone foi feito, você pode importar o `ScheduleCSP` para seu workspace do Eclipse:
* Selecione no menu superior `File->Import...`<br> 
* Na janela `Import` selecione `General->Existing Projects into Workspace`:<br>
  <img src="images/eclipse_import_archive_existing.png"> <br>
* Clique em `Next >`.
* Na janela `Import Projects`, em `Select root directory:`, clique em `Browse...` para encontrar o repositório baixado.<br>
<img src="images/eclipse_root_directory.png"> <br>
* Clique em `Finish`. 

### Usando diretamente o Github
_Note:_ Você precisa de uma conta do Github para essa seção funcionar corretamente
* Selecione o item `File->Import...`
* Na janela `Select`, 
  select `Git->Projects from Git`:<br>
  <img src="images/eclipse_select_projects_from_git.png"> <br>
* Clique em `Next >`.
* Na seção  `Select Repository Source`, escolha `Clone URI`:<br>
  <img src="images/eclipse_select_repository_source.png"> <br>
* Clique em `Next >`.
* Em `Source Git Repository`, digite a URI `https://github.com/juanbomfim22/AIproject` 
  para o projeto e suas credenciais do Github `User:` e `Password:`:<br>
  <img src="images/eclipse_source_git_repository.png"> <br>
* Clique em `Next >`.
* Na seção `Branch Selection` dialog, escolha a branch `master` <br>
* Clique em `Next >`.
* Na seção `Local Destination`, escolha em `Directory:` onde a cópia do projeto será colocada:<br>
  <img src="images/eclipse_local_destination.png"> <br>
* Clique em `Next >`.
* Em `Select a wizard to use for importing projects` escolha a opção `Import existing projects`:  (_Nota_: essa etapa pode demorar um pouco, por estar fazendo o download dos arquivos):<br>
  <img src="images/eclipse_select_a_wizard.png"> 
* Clique em `Next >`.
* Clique em `Finish` button. Agora você deve ser capaz de trabalhar com o projeto no Eclipse. 