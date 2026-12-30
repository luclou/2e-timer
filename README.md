# 2e Timer

Temporizador visual: um disco vermelho que encolhe à medida que o tempo passa.

**App:** https://timer.luclou.com

Funciona no browser e pode ser instalado como app. Depois de instalado, foi
feito para abrir também sem rede.

## Usar

- Arrastar o disco para definir a duração, até 60 minutos.
- `Espaço` inicia e pausa.
- Com o mostrador selecionado, `←` `↑` acrescentam 1 minuto, `→` `↓` tiram 1
  minuto, e `PageUp` / `PageDown` acrescentam ou tiram 5.
- Opções: alarme sonoro, mostrar números, tema (automático, claro ou escuro) e
  ecrã inteiro.
- O ecrã fica ligado durante a contagem, quando o browser o permite.

As preferências ficam guardadas no próprio browser. Não há contas.

## Instalar

- **Chrome / Edge:** ícone de instalar na barra de endereço.
- **Safari no Mac:** Ficheiro → Adicionar ao Dock.
- **iPhone / iPad:** Partilhar → Adicionar ao ecrã principal.

Quem o instalou a partir de um endereço antigo (`flow.luclou.com/2et` ou
`luclou.github.io/2e-timer`) deve apagá-lo e instalar a partir do atual.

## Desenvolver

São só ficheiros estáticos, sem dependências nem construção:

| Ficheiro | O que é |
|---|---|
| `index.html` | a app inteira: marcação, estilos e código |
| `sw.js` | service worker: rede primeiro, cópia guardada quando não há rede |
| `manifest.webmanifest` | nome, ícones e janela da app instalada |
| `icons/` | ícones e favicon |

```bash
python3 -m http.server 8000
```

Abrir `http://localhost:8000`. Com duplo clique no ficheiro o temporizador
funciona, mas não dá para o instalar.

- Os caminhos são todos relativos, para a app funcionar na raiz de um domínio ou
  numa subpasta. Manter assim.
- Ao alterar ficheiros da app, aumentar a versão em `CACHE`, no `sw.js`.

## Publicar

O GitHub Pages serve o ramo `main` a partir da raiz. Cada push publica o site,
normalmente em poucos minutos.

O domínio está no ficheiro `CNAME`, que não se pode apagar. No DNS é um registo
`CNAME` de `timer` para `luclou.github.io`, sem proxy, para o GitHub conseguir
renovar o certificado. O endereço `luclou.github.io/2e-timer` redireciona para lá.

## Origem

Nasceu nesta pasta em setembro de 2026 e foi alojado pela
[Flow](https://github.com/luclou/flow), em `/2et`. Desde 30 de dezembro de 2026
é um projeto independente, e é aqui que se fazem as alterações.
