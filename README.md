# BlueRetro Mapper

Página web de arquivo único para remapear os botões de um controle (PS4 ou Switch Pro → GameCube) em um adaptador [BlueRetro](https://github.com/darthcloud/BlueRetro), usando Web Bluetooth.

## Recursos

- Conecta ao adaptador por Bluetooth (BLE) direto do navegador
- Seletor **Tipo de controle** no topo: **PS4** ou **Switch Pro** (a escolha fica salva no navegador)
- Mostra o controle escolhido e o que cada botão vira no GameCube
- Aplica um layout pronto (**Aplicar meu layout**)
- **Desfazer mudanças**, **Baixar backup** e **Salvar no adaptador**
- **Meus perfis**: guarda mapeamentos com nome no navegador para reaplicar depois, e exporta ou importa cada perfil como arquivo `.json`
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

## Perfis

- **Salvar perfil** guarda no navegador o mapeamento que está na tela, inclusive mudanças ainda não gravadas no adaptador. O tipo de controle escolhido fica registrado só como informação.
- **Aplicar** substitui o mapeamento do slot selecionado na tela. Nada vai para o adaptador até você clicar em **Salvar no adaptador**. Um perfil pode ser aplicado em qualquer slot.
- **Exportar** baixa o perfil como `blueretro-perfil-<nome>.json`. **Importar arquivo** aceita esses arquivos e também os backups gerados por **Baixar backup**. Arquivos com valores fora do esperado são recusados com uma mensagem.
- Os perfis ficam no armazenamento local do navegador: limpar os dados do site apaga todos eles, e abrir a página por `file://` ou por `http://localhost` mostra listas separadas. Exporte os perfis que quiser manter.

## Dicas

- O adaptador aceita uma conexão de configuração por vez. Desconecte de outros dispositivos antes.
- Baixe o backup antes de salvar mudanças.
