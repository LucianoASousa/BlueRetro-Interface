# BlueRetro Mapper

Página web de arquivo único para remapear os botões de um controle (PS4 ou Switch Pro → GameCube) em um adaptador [BlueRetro](https://github.com/darthcloud/BlueRetro), usando Web Bluetooth.

## Recursos

- Conecta ao adaptador por Bluetooth (BLE) direto do navegador
- Seletor **Tipo de controle** no topo: **PS4** ou **Switch Pro** (a escolha fica salva no navegador)
- Mostra o controle escolhido e o que cada botão vira no GameCube
- Aplica um layout pronto (**Aplicar meu layout**)
- **Desfazer mudanças**, **Baixar backup** e **Salvar no adaptador**
- Botões alterados e ainda não salvos ficam destacados em laranja

## Requisitos

- Google Chrome ou Edge (Safari e Firefox não têm Web Bluetooth)
- Adaptador BlueRetro ligado, com firmware que expõe o serviço de configuração por BLE
- Bluetooth ativado no computador

## Como usar

1. Abra o `index.html` no Chrome. Se preferir, sirva localmente:
   ```bash
   python3 -m http.server 8000
   ```
   e acesse `http://localhost:8000`.
2. Ligue o console com o adaptador plugado.
3. Clique em **Conectar ao BlueRetro** e escolha o dispositivo `BlueRetro...` na lista.
4. Clique em um botão do controle, escolha o destino no GameCube e clique em **Salvar no adaptador**.

## PS4 x Switch Pro

O mapeamento do BlueRetro usa índices genéricos de botão, então o seletor só troca os nomes e o desenho (ZL/ZR/L/R, A/B/X/Y, +, −, Home, Capture). Equivalências:

| PS4 | Switch Pro |
|---|---|
| ✕ / ○ / □ / △ | B / A / Y / X |
| L1 / R1 | L / R |
| L2 / R2 | ZL / ZR |
| SHARE / OPTIONS | − / + |
| PS / TouchPad | Home / Capture |

O botão Capture é mapeado pelo mesmo índice do TouchPad; confira no seu controle se ele responde.

## Dicas

- O adaptador aceita uma conexão de configuração por vez. Desconecte de outros dispositivos antes.
- Baixe o backup antes de salvar mudanças.
