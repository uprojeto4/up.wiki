### Ao clicar no OptionsMenu, o app para

Solução [aqui](https://stackoverflow.com/questions/44712605/android-overflow-menu-nullpointerexception-when-clicking-three-dots)

### Erro ao adicionar bibliotecas

Ao adicionar bibliotecas conferir versão dos compiladores no arquivo build.gradle (Module:app), todos tem que estar igual 26.+

### Remover pasta do remoto

``git rm -r --cached some-directory

``git commit -m 'Remove the now ignored directory "some-directory"'

``git push origin master