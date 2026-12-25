# Correções para o Sky Banda 1.0

Feitas sobre o `Sky-Banda-codigo-fonte.zip` da release v1.0. Aplique **na ordem**, porque algumas mexem no mesmo arquivo.

| Arquivo | O que corrige | Issue |
|---|---|---|
| `01-moldura-clara.patch` | Área esbranquiçada ao aumentar a janela | #1 |
| `02-fundo-some.patch` | Fundo some e a janela pisca ao redimensionar | #2 |
| `03-loop-barra-de-baixo.patch` | Modo loop: botões de baixo fora da tela | #3 |
| `04-loop-menu-mais.patch` | Modo loop: menu "Mais" ocupa a tela toda | #4 |
| `05-tocar-livre-metronomo.patch` | Tocar livre: metrônomo cortado | #5 |
| `06-ajustes-visuais.patch` | Alinhamento, textos cortados e botões pequenos | #6 |
| `07-escala-da-interface.patch` | A interface encolhe em janela menor que 1440×900 | #9 |
| `08-menus-dos-luminhos.patch` | Menus dos Luminhos fecham ao clicar fora e têm um visual só | #10 |

## Como aplicar

Com esta pasta `correcoes` dentro da pasta `Sky-Banda-codigo-fonte`, abra o Git Bash nela e rode:

```bash
for p in correcoes/0*.patch; do git -c core.autocrlf=false apply --whitespace=nowarn "$p"; done
```

Se a pasta do código estiver dentro de outro repositório Git, rode a partir da raiz dele com `--directory`.

Depois é só compilar com `bash rust/montar.sh`. A `01`, a `07` e a `08` mexem no Rust.
