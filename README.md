# Kynos-App
Aplicativo teste Kynos
Este pacote contém uma primeira versão navegável do sistema KYNOS.

## Como abrir
- Extraia o ZIP.
- Abra `index.html` no navegador para testar localmente.
- Para instalar como PWA e testar em celular, publique os arquivos em uma hospedagem HTTPS (por exemplo, GitHub Pages ou Netlify) e use "Adicionar à tela inicial".

## Funcionalidades nesta versão
- Cadastro de tutores e cães.
- Cadastro de pacotes e registro de aulas realizadas.
- Cadastro de hospedagens com cálculo estimado de diárias.
- Lançamento manual de recebimentos.
- Painel resumido e prévia do portal do cliente.
- Identidade visual escura/dourada com a logo original fornecida, sem alterações.

## IMPORTANTE — limites desta versão
Esta é uma demonstração funcional local. Os dados são gravados no `localStorage` do navegador e permanecem apenas naquele dispositivo/navegador. Não há ainda contas com senha, sincronização entre dispositivos, banco de dados online, backups automáticos ou isolamento seguro entre clientes. O "Portal do cliente" é somente uma prévia administrativa, não um login real.

Antes de cadastrar dados reais de clientes, é necessário implementar autenticação e banco de dados online com regras de acesso por usuário (por exemplo, Supabase), política de privacidade, consentimento e rotina de backup. Não utilize esta versão local para armazenar dados sensíveis ou informações médicas detalhadas.

A logo original está em `assets/logo-original.jpg` e é usada sem recorte ou alteração.
