# TVHeitor

**TVHeitor — Sua televisão, seu entretenimento, em um só lugar!**

Estrutura inicial do projeto: site React, API Node/Express e catálogo inicial com 123 canais.

## Requisitos
- Node.js 20+
- npm 10+

## Executar localmente
1. Copie `apps/api/.env.example` para `apps/api/.env`.
2. Instale dependências na raiz: `npm install`.
3. Inicie API e site: `npm run dev`.
4. Site: http://localhost:5173 · API: http://localhost:3333

## Painel administrativo
Acesse `/admin` no site e informe a chave definida em `ADMIN_API_KEY` no arquivo `apps/api/.env`.
O acesso dos espectadores é sem cadastro/login. O painel administrativo é protegido por chave.

## Cadastrar transmissões
No painel, selecione um canal e informe:
- URL HLS (`.m3u8`) de uma transmissão cuja distribuição você esteja autorizado a realizar;
- URL opcional do logotipo.

Os canais começam sem URL de transmissão. A lista de nomes é apenas um catálogo inicial; ela não concede direitos de retransmissão. Não use links de terceiros sem autorização dos titulares.

## Estrutura
- `apps/web`: interface React + Vite + TypeScript.
- `apps/api`: API Express e catálogo JSON.
- `apps/api/data/channels.json`: canais e categorias iniciais.

## Próximas etapas
1. Definir identidade visual final e logotipos licenciados.
2. Configurar hospedagem, domínio e HTTPS.
3. Migrar o catálogo JSON para PostgreSQL.
4. Implementar armazenamento seguro de credenciais e trilha de auditoria.
5. Publicar apps Android/Android TV e LG webOS após adaptar navegação por controle remoto.

## Observações
Esta é uma base de desenvolvimento, não uma plataforma de transmissão pronta para produção. O player só tenta reproduzir URLs inseridas por um administrador. Para produção, use HTTPS, validação de origem, limites de acesso, monitoramento e revisão de segurança.
