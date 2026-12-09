# Paixão Doces · Gestão (versão real)

Arquivos do app (todos na raiz do repositório):
index.html, fb.bundle.js, jspdf.min.js, sw.js, manifest.webmanifest, icon-192.png, icon-512.png

## Publicar no GitHub Pages
1. No repositório, clique em Add file > Upload files e arraste TODOS os arquivos acima (não a pasta).
2. Confirme em Commit changes.
3. Settings > Pages > Build and deployment > Deploy from a branch > Branch: main, pasta /(root) > Save.
4. Em 1 a 2 minutos o app abre em https://paixao-doces.github.io/gestao/
5. No Firebase: Authentication > Configurações > Domínios autorizados > Adicionar domínio: paixao-doces.github.io

## Usar no celular
Abra o endereço no navegador do celular e use "Adicionar à tela inicial". O app abre como aplicativo e funciona sem internet depois do primeiro acesso.

## Regras de segurança (Firestore)
O arquivo firestore.rules tem as regras. Só os e-mails listados nele leem e gravam. Para incluir outro e-mail, acrescente na lista e publique de novo no Firebase (Firestore > Regras > Publicar).
