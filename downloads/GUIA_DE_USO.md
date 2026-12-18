# LRT Studio 2.7.1: mini guia de uso

Um resumo rápido de cada ferramenta. Antes de começar:

- Abra o **DaVinci Resolve Studio** com o projeto e a timeline, depois abra o **LRT Studio**.
- O topo da janela mostra a conexão. Se aparecer **Resolve unavailable**, confira *External scripting = Local* no Resolve e clique em **Refresh**.
- **Trabalhe sempre numa cópia do projeto.** Várias ferramentas criam timelines, alteram markers ou inserem mídia.
- Em qualquer tela, **Help > User Guide** abre o guia completo (português ou inglês).

---

## 📋 Import Markers: markers a partir de planilha

**Para quê:** transformar uma planilha de pedidos (VFX, cleanup, notas de revisão) em markers na timeline.

1. Abra a timeline de destino no Resolve.
2. Escolha o arquivo **CSV, XLSX ou XLSM** e indique as colunas: cabeçalho, **TC IN**, TC OUT (opcional), nome e notas.
3. Se a planilha tiver vários episódios, ative **Filtrar por sequência / episódio** e escolha a coluna e o episódio.
4. Defina cor e duração dos markers e confira o **preview**. Só entram os TCs que caem dentro da timeline (marque *Mostrar também TCs fora da timeline* para vê-los).
5. Para TCs duplicados, escolha **Agrupar** (um marker com as notas juntas) ou **Offset** (markers deslocados).
6. Escolha o modo e clique em **Importar markers**:
   - **Markers Only**: só cria os markers na timeline atual.
   - **Markers + Duplicate (API: nova timeline)**: cria os markers e uma timeline nova com os planos marcados.
   - **XML Timeline**: grava os markers na timeline original e cria uma timeline nova `_VFX_PULL` com os planos e camadas.

💡 **Inspetor** mostra as notas do shot selecionado e **Log** mostra o relatório da operação.

---

## 🏷️ Marker Manager: renomear e colorir markers em lote

**Para quê:** padronizar nomes de shots (ex.: `EP101_0010`, `EP101_0020`…) e organizar cores.

**Naming & Sequence** (numeração)
1. Atualize a timeline ativa e, se quiser, filtre por cor.
2. Configure prefixo/sufixo, se mantém o nome original (*Keep original*), início, incremento e número de dígitos.
3. Confira a coluna **New name**. Dê dois cliques para editar um nome à mão.
4. Marque as linhas e aplique.

**Find & Replace** (localizar e substituir)
- Escolha **Partial**, **Exact** ou **Regex**, use os presets prontos (remover números, versões, espaços) e clique em **Apply Replace**.
- Use **Save / Import / Export** para guardar regras próprias.

**Color by name / Add prefix**: troca a cor ou acrescenta um prefixo nos markers cujo nome *contém*, *é igual* ou *começa com* um texto.

💡 Antes de aplicar, o app salva um backup dos markers. **Undo Last Apply** desfaz a última aplicação, só durante a sessão aberta. Revise nomes vazios ou repetidos antes de aplicar.

---

## 🎞️ VFX Pull: timeline de pull a partir dos markers

**Para quê:** montar automaticamente a timeline com os planos pedidos para VFX, a partir dos markers já existentes.

1. Abra a timeline que tem os markers dos shots.
2. Clique em **Refresh preview** e filtre por **Marker color** e/ou por nome.
3. Selecione os markers (cada marker leva o plano com todas as suas camadas).
4. Escolha **Take color**, a cor que os takes copiados vão ter na timeline nova (azul por padrão).
5. Clique em **Create XML Timeline**. Ele cria `<timeline>_VFX_PULL` (depois `_VFX_PULL_02`, `_03`…).

⚠️ **Sempre confira visualmente** a timeline nova: velocidade/retime, keyframes, reposicionamento (scaling/crop) e grade podem mudar na cópia. Status *Ready* indica só que a estrutura está ok. Use a timeline original como fonte, não a cópia.

---

## 🧩 EXR Import: trazer os VFX de volta

**Para quê:** importar os EXR entregues pelo VFX e colocá-los no lugar certo da timeline.

1. Na aba **01 Source / Browser**, escolha a pasta raiz e os filtros (subpastas, caminhos, tipo de mídia) e faça a busca.
2. Na aba **02 Timeline Conform**, confira a correspondência com os markers, escolha a versão de cada shot e verifique intervalos e **frames faltando**.
3. Escolha se só importa no Media Pool ou se também insere na timeline (*Inserir midia na timeline*), e defina track e atributos.

⚠️ Os EXR costumam vir com os efeitos já aplicados ("baked"). Revise cada clipe inserido para não aplicar retime, reposicionamento ou grade em dobro.

---

## 🎬 Conform Studio: importar e conformar mídia

**Para quê:** importar uma pasta de mídia, organizar bins, criar timelines e pedir ao Resolve a detecção de cortes.

1. Escolha a pasta de origem (marque **Subpastas** se precisar) e faça a busca.
2. Selecione os arquivos na fila. Se quiser, marque **Ajustar resolução e FPS ao arquivo** e **Continuar se houver erro**.
3. Inicie o conform. **Mostrar log** acompanha o andamento.

⚠️ Revise manualmente cortes, fades, dissolves e as configurações da timeline criada.

---

## 🆘 Problemas e feedback

- **Desconectado:** confira se o Resolve está aberto, *External scripting = Local* e clique em **Refresh**.
- **Preview vazio:** confira o intervalo da timeline, os filtros, os nomes de arquivos e as pastas.
- **Erro numa operação:** pare, veja o **Log** e relate o problema.

Para relatar bugs ou sugestões: **Help > Send Feedback** ou **Settings > Open Notion center**. Conte o sistema, a versão do Resolve, o que fez e o que aconteceu.
⚠️ Não envie prints ou logs com nomes de clientes ou projetos sem revisar.
