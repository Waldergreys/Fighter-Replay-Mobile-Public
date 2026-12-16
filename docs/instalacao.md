# Instalação, atualização e migração

[English](install.en.md)

## Instalar

1. Em [Releases](https://github.com/Waldergreys/Fighter-Replay-Mobile-Public/releases), escolha a versão estável e baixe `fighter-replay-community.apk`. Se ainda não houver versão estável, não há APK oficial disponível. Não use APKs repostados em outras páginas.
2. Compare o SHA-256 com o da Release, se quiser conferir o arquivo. No Windows: `Get-FileHash .\fighter-replay-community.apk -Algorithm SHA256`.
3. Abra o APK. Se o Android pedir permissão para instalar dessa origem, conceda apenas ao app que abriu o arquivo; você pode revogá-la depois. Não desative o Play Protect.
4. Abra o Fighter Replay Mobile. Requisitos: **Android 10 (API 29) ou posterior e ARM64**. Reserve espaço para os ZIPs importados e para os vídeos que exportar.

## Importar ROMs e BIOS

Em **ROMs e BIOS → Importar pasta de ZIPs**, escolha a pasta com os seus arquivos compatíveis. Também é possível importar cada arquivo com **Importar ROM** e **Importar BIOS**. Mantenha os ZIPs intactos, sem descompactar nem renomear um conjunto incompatível. Para o KOF 2002 padrão, o app procura `kof2002.zip` e `neogeo.zip`. Variantes de jogo precisam do conjunto correspondente ao replay. Nenhum jogo ou BIOS é distribuído com o APK.

Para abrir um replay, use um link público compatível. Para assistir a uma partida pública em andamento, abra **Ao Vivo**. O catálogo ao vivo depende de FightSet e Fightcade.

## Atualizar

Use **Configurações → Verificar atualizações**. O app consulta a Release estável no GitHub, valida origem, tamanho, SHA-256, pacote, versão e certificado do APK e só então oferece a instalação pelo Android. Uma atualização oficial com o mesmo pacote e certificado e número de versão maior mantém os dados. Não desinstale para atualizar.

## Migrar de uma versão pessoal ou de teste

As edições pessoal/teste e comunitária podem usar pacotes ou assinaturas diferentes; não instale uma por cima da outra. Mantenha a antiga instalada até confirmar a migração.

1. Na versão antiga, use **Configurações → Exportar dados locais**, se disponível. Salve o JSON num local escolhido por você.
2. Instale a edição comunitária separadamente. Nela, use **Configurações → Importar dados locais** e selecione o JSON.
3. Confira favoritos, histórico e preferências antes de remover a versão antiga. Os dados compatíveis são mesclados; as preferências já existentes na edição de destino têm prioridade.
4. Reimporte ROMs e BIOS e guarde ou transfira seus MP4 separadamente. O JSON não inclui ROMs, BIOS, cache, credenciais nem vídeos exportados.

Se a versão antiga não tiver **Exportar dados locais**, não a desinstale: a migração depende de uma versão ponte compatível com o pacote e o certificado antigos.
