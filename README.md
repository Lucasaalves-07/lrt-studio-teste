# LRT Studio — versão de teste

O LRT Studio automatiza tarefas repetitivas de conform, online e VFX no **DaVinci Resolve Studio**: Import Markers (a partir de CSV/XLSX), Marker Manager, VFX Pull, EXR Import e Conform Studio.

Esta página distribui **versões de teste**. Use sempre uma **cópia** do projeto.

## ⬇️ Download

Baixe a versão mais recente na página de **[Releases](https://github.com/Lucasaalves-07/lrt-studio-teste/releases/latest)**:

| Sistema | Arquivo |
|---|---|
| macOS | `LRT_Studio_<versão>_Teste_macOS.zip` |
| Windows | `LRT_Studio_<versão>_Teste_Windows.zip` |

Cada release traz `SHA256SUMS.txt` para conferir a integridade do download.

## Antes de instalar

1. **DaVinci Resolve Studio 20** (a versão gratuita não aceita scripts externos).
2. No Resolve: *Preferences > System > General > External scripting using* = **Local**. Reinicie o Resolve.
3. **Python 3.11** de [python.org](https://www.python.org/downloads/). No Windows, marque *Add python.exe to PATH* na primeira tela do instalador.

## Instalar

- **macOS:** descompacte e dê dois cliques em `Instalar LRT Studio.command`. Na primeira vez, o macOS bloqueia o arquivo porque ele não é assinado: vá em *Ajustes do Sistema > Privacidade e Segurança* e clique em **Abrir Mesmo Assim**.
- **Windows:** clique com o botão direito no ZIP, escolha **Extrair Tudo** e dê dois cliques em `Instalar LRT Studio.bat`. Se aparecer "O Windows protegeu o computador", clique em **Mais informações > Executar assim mesmo**.

A primeira instalação baixa o PySide6 e leva alguns minutos. Depois, abra o Resolve com um projeto e abra **LRT Studio** pelo atalho criado. O passo a passo completo está no `LEIA-ME PRIMEIRO.txt` dentro do ZIP.

Para desinstalar, use `Desinstalar LRT Studio` no mesmo pacote. Ele não mexe no Resolve, nos projetos nem no Python.

## Relatar problemas

Use **Help > Send Feedback** no LRT Studio ou fale diretamente com quem te enviou o link. Informe o sistema, a versão do Resolve e o que aconteceu.

⚠️ **Não publique logs, prints de projetos ou nomes de clientes em issues públicas** deste repositório.

---

Software em teste, sem garantia. Todos os direitos reservados.
