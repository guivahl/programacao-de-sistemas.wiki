Neste projeto utilizaremos como base para formatação dos arquivos .java o [modelo desenvolvido pelo google.](https://google.github.io/styleguide/javaguide.html)
Com a ideia de manter o mesmo padrão de formatação de código, utilizaremos o citado modelo tanto no VSCode quanto no Intellij.

***
# Aplicando a formatação no VSCode
Para configurar o VSCode de forma a formatar automaticamente os arquivos .java, basta adicionar umas poucas linhas de códigos, assim como sugerido em parte da [documentação](https://code.visualstudio.com/docs/java/java-linting) do próprio Visual Studio. Tal configuração poderá ser utilizada tanto globalmente no VSCode quanto localmente no conjunto de pastas do projeto.

### Configuração global
- Navegue até a aba "View" e logo após clique em "Command Pallet". Se preferir pode utilizar o comando Ctrl + Shift + P.
![Captura de tela de 2022-09-14 08-55-10](https://user-images.githubusercontent.com/58444261/190147196-a5a66e6b-1fac-417d-9e94-eb66f0caa992.png)

- Digite "user settings" e selecione a opção demonstrada:
![Captura de tela de 2022-09-14 08-57-11](https://user-images.githubusercontent.com/58444261/190147434-de08cb33-ec61-4b63-940a-bdcfbae944d3.png)

- Após ter aberto o arquivo .json de configuração de usuário, acrescente as seguintes duas linhas de código:
`"java.format.settings.url": "https://raw.githubusercontent.com/google/styleguide/gh-pages/eclipse-java-google-style.xml",
 "java.format.settings.profile": "GoogleStyle"`

### Configuração Local
- Crie uma pasta chamada ".vscode" na pasta raiz do projeto

- Dentro da pasta criada crie um arquivo chamado "settings.json"

- No arquivo criado adicione o seguinte código:
`{
"java.format.settings.url": "https://raw.githubusercontent.com/google/styleguide/gh-pages/eclipse-java-google-style.xml",
"java.format.settings.profile": "GoogleStyle"
}`

### Realizando a formatação
Para realizar a formatação basta utilizar o comando Ctrl + Shift + I ou então basta clicar em um espaço vazio no arquivo aberto e depois clique em "Format Document".

- Formatação automática ao salvar
Para fazer com que o editor formate automaticamente o arquivo ao salvar o mesmo, basta adicionar o trecho de código descrito a seguir ou no arquivo de configurações de usuário geral ou no arquivo "settings.json", ambos descritos anteriormente.
`"[java]": {
"editor.formatOnSave": true
}`

***
# Aplicando a formatação no Intellij Idea Community version
Para aplicar a formatação no Intellij, basta instalar o plugin próprio da formatação que iremos utilizar, assim como descrito nesta (postagem)(https://stackoverflow.com/questions/42979700/how-to-configure-google-java-code-formatter-in-intellij-idea-17) no site Stack Overflow.

- Navegue até a aba "File" e logo após clique em "Settings"
![image](https://user-images.githubusercontent.com/58444261/190151089-fe77b9e5-0201-436a-9293-badb3bd1e96e.png)

- Na nova janela que abriu clique em "Plugins"
![Captura de tela de 2022-09-14 09-17-55](https://user-images.githubusercontent.com/58444261/190151467-9eb1e45d-0c1c-470d-aae4-f89d1a615a79.png)

-- Alternativamente é possível utilizar o comando Ctrl + Shift + A, digitar "plugins" e selecionar a primeira opção que aparecer

- Na tela do marketplace dos plugins, procure por "google-java-format" na aba de busca e clique em "install" logo ao lado do plugin condizente com o nome buscado

- Reinicie o Intellij

- Após a reinicialização, vá em File -> Settings novamente e clique em "google-java-format Settings"

- Garanta que a caixa ao lado de "Enable google-java-format" esteja selecionada e logo após clique em "OK" no canto inferior direito da janela
![Captura de tela de 2022-09-14 09-23-28](https://user-images.githubusercontent.com/58444261/190152967-ac2c20be-c044-486b-ac04-bcf19f865bd8.png)


Assim a IDE deverá estar apropriadamente configurada para a formatação automática dos arquivos de acordo com o modelo escolhido para o projeto

***