# concursohub-releases

Repositório público que hospeda:
- Releases do app desktop **Concurso Hub** (Windows .exe)
- Landing page em [concurso.daclog.com.br](https://concurso.daclog.com.br)

## Pra usuários

Acesse [concurso.daclog.com.br](https://concurso.daclog.com.br) e clique em "Baixar pra Windows".

## Pra mantenedores

Releases são publicadas automaticamente pelo `electron-builder` no repo principal `ConcursoHUB`:

```powershell
cd C:\ConcursoHUB\app
# bump version no package.json
npm run release
```

Configuração:
- Repo principal (privado): `danilocarvalho21/ConcursoHUB`
- Repo releases (público): `danilocarvalho21/concursohub-releases`
- Token: `GH_TOKEN` env var (escopo `repo`)
- Auto-update: `electron-updater` lê `latest.yml` deste repo

Pra forçar nova versão pra todos os usuários, basta publicar novo release. Apps abertos detectam em até 6h.
