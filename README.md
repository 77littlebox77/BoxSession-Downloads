# Box Session — downloads

**[Descarregar a Box Session](https://box-session.vercel.app/#downloads)**

Este repositório público distribui as versões de ensaio da Box Session. O repositório de desenvolvimento mantém-se privado.

## Windows

- [Instalador da última versão](https://github.com/77littlebox77/BoxSession-Downloads/releases/latest/download/BoxSession-Setup.exe)
- [Alternativa portátil ZIP](https://github.com/77littlebox77/BoxSession-Downloads/releases/latest/download/BoxSession-Windows.zip)
- [Notas das versões](https://github.com/77littlebox77/BoxSession-Downloads/releases)

Requer Windows 10/11 de 64 bits e Edge, Chrome ou Brave. O runtime Node.js está incluído. O instalador cria os atalhos e não pede direitos de administrador.

A app verifica atualizações ao abrir e a cada 30 minutos. Também podes verificar em **Preferências → Atualizações**. Guarda o trabalho e fecha a app antes de executar um novo instalador. Os dados ficam em `%LOCALAPPDATA%\BoxSession\Data`, fora da pasta de instalação, e são conservados nas atualizações.

Esta é uma versão de ensaio: usa contas e dados fictícios. O instalador ainda não tem assinatura de editor; o Windows pode mostrar um aviso de aplicação desconhecida. Os ficheiros `SHA256SUMS.txt` e `update.json` acompanham cada publicação.

## Android

A app Android continua em desenvolvimento. Não é distribuído um APK enquanto não existir uma versão validada e um canal de assinatura estável.

## Publicação automática

Uma atualização na branch principal do projeto privado coloca a compilação em fila. O processo compila e testa a app, cria o instalador e o ZIP e publica os ficheiros juntos. Se falhar, a versão anterior continua disponível. Não são publicados dados locais de utilizadores, credenciais ou a pasta de desenvolvimento.
