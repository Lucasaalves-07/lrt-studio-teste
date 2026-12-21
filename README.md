# LRT Studio — versão de teste

O LRT Studio automatiza tarefas repetitivas de conform, online e VFX no **DaVinci Resolve Studio**: Import Markers (a partir de CSV/XLSX), Marker Manager, VFX Pull, EXR Import e Conform Studio.

Esta página distribui **versões de teste**. Use sempre uma **cópia** do projeto.

## ⬇️ Download — versão 2.7.1

| Sistema | Download direto |
|---|---|
| **macOS** | [LRT_Studio_2.7.1_Teste_macOS.zip](https://github.com/Lucasaalves-07/lrt-studio-teste/raw/main/downloads/LRT_Studio_2.7.1_Teste_macOS.zip) |
| **Windows** | [LRT_Studio_2.7.1_Teste_Windows.zip](https://github.com/Lucasaalves-07/lrt-studio-teste/raw/main/downloads/LRT_Studio_2.7.1_Teste_Windows.zip) |
| **Linux** | [LRT_Studio_2.7.1_Teste_Linux.zip](https://github.com/Lucasaalves-07/lrt-studio-teste/raw/main/downloads/LRT_Studio_2.7.1_Teste_Linux.zip) |

Não precisa de conta no GitHub. Para conferir a integridade do download, use [`SHA256SUMS.txt`](downloads/SHA256SUMS.txt).

📖 **[Mini guia de uso de cada ferramenta](downloads/GUIA_DE_USO.md)**: Import Markers, Marker Manager, VFX Pull, EXR Import e Conform Studio.

**Novidade da 2.7.1:** *Settings > Open Notion center* já abre o formulário para relatar problemas, sem configurar nada. **Novo:** versão para Linux (Resolve em `/opt/resolve`; a Blackmagic dá suporte oficial ao Rocky Linux).

## Antes de instalar

1. **DaVinci Resolve Studio 20** (a versão gratuita não aceita scripts externos).
2. No Resolve: *Preferences > System > General > External scripting using* = **Local**. Reinicie o Resolve.
3. **Python 3.11** de [python.org](https://www.python.org/downloads/). No Windows, marque *Add python.exe to PATH* na primeira tela do instalador. No Linux, pelo gerenciador de pacotes: `sudo dnf install python3.11 xcb-util-cursor` (Rocky/Fedora) ou `sudo apt install python3 python3-venv libxcb-cursor0` (Ubuntu/Debian).

## Instalar

- **macOS:** descompacte e dê dois cliques em `Instalar LRT Studio.command`. Na primeira vez, o macOS bloqueia o arquivo porque ele não é assinado: vá em *Ajustes do Sistema > Privacidade e Segurança* e clique em **Abrir Mesmo Assim**.
- **Windows:** clique com o botão direito no ZIP, escolha **Extrair Tudo** e dê dois cliques em `Instalar LRT Studio.bat`. Se aparecer "O Windows protegeu o computador", clique em **Mais informações > Executar assim mesmo**.
- **Linux:** descompacte, abra um terminal na pasta e rode `bash "Instalar LRT Studio.sh"`. Não precisa de sudo; o atalho aparece no menu de aplicativos.

A primeira instalação baixa o PySide6 e leva alguns minutos. Depois, abra o Resolve com um projeto e abra **LRT Studio** pelo atalho criado. O passo a passo completo está no `LEIA-ME PRIMEIRO.txt` dentro do ZIP.

Para desinstalar, use `Desinstalar LRT Studio` no mesmo pacote. Ele não mexe no Resolve, nos projetos nem no Python.

## Relatar problemas

Use **Help > Send Feedback** ou **Settings > Open Notion center** no LRT Studio (os dois abrem o formulário de feedback), ou fale diretamente com quem te enviou o link. Informe o sistema, a versão do Resolve e o que aconteceu.

⚠️ **Não publique logs, prints de projetos ou nomes de clientes em issues públicas** deste repositório.

---

Software em teste, sem garantia. Todos os direitos reservados.
