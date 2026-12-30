# 2e Timer

Temporizador visual: um disco vermelho que encolhe à medida que o tempo passa.
Funciona no browser e pode ser instalado como app, também offline.

São só ficheiros estáticos, sem dependências nem construção. Para experimentar:

```bash
python3 -m http.server 8000
```

Os caminhos são todos relativos: a app funciona na raiz de um domínio ou numa
subpasta. Ao alterar ficheiros, aumentar a versão em `CACHE`, no `sw.js`.
