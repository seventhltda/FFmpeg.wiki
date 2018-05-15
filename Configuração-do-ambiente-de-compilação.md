### Configuração do ambiente de compilação


Instalar o MSYS2 (http://www.msys2.org/) em C:\msys64


\\\\seventhnas\Instalações\Appz\MSYS2\msys2-x86_64-20161025.exe


- Seguir o wizard até o final;
- Deixar o chebox do "Run..." marcado e executar o MSYS2;
- No bash, digitar os comandos (ele solicitará a confirmação):
  - pacman -Syu
- Caso apareçam os seguintes conflitos, prossiga com "Sim"
  - msys2-runtime e catgets estão em conflito. Remover catgets? [s/N] s
  - msys2-runtime e libcatgets estão em conflito. Remover libcatgets? [s/N] s
- Provavelmente será necessário reiniciar o MSYS2, feche a janela do bash;
- Abra o MSYS2 novamente
  - via atalho criado pelo installer ou;
  - C:\msys64\msys2_shell.cmd -msys
- Novamente no bash:
  - pacman -Su
  - Repita o comando até que não exista nenhuma atualização a ser feita;
  - Instale os pacotes do MSYS2:
    - pacman -S make pkg-config diffutils yasm tar patch
  - Instale os pacotes + toolchains do mingw32-w64, x86:
    - pacman -S mingw-w64-i686-yasm mingw-w64-i686-gcc mingw-w64-i686-SDL mingw-w64-i686-SDL2
  - Instale os pacotes + toolchains do mingw32-w64, x64:
    - pacman -S mingw-w64-x86_64-yasm mingw-w64-x86_64-gcc mingw-w64-x86_64-SDL mingw-w64-x86_64-SDL2
  - Feche a janela do bash;


O ambiente está configurado!