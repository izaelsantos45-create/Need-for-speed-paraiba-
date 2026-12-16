# Street Tuning 3D v3 - NFS Mobile

Jogo 3D de carros tunados inspirado em *Need for Speed*, feito com **Three.js (WebGL2)** e **Web Audio API** para rodar direto no navegador do celular via **GitHub Pages**.

## Novidades da Versão 3
- **Tráfego de Carros na Pista (Liga/Desliga):** Carros NPC (sedans e vans) com faróis e lanternas andando nas faixas da pista.
  - **Raspão (Near Miss):** Ultrapassar de perto acima de 110 km/h dá bônus de **+15% de Nitro** com aviso na tela.
  - **Colisão com Faíscas:** Impacto gera faíscas, tremor na câmera e desaceleração realista sem travar o jogo.
- **Som 100% Sintetizado no Navegador (Web Audio API):**
  - Ronco de motor com câmbio de **6 marchas** (e indicador de marcha na tela).
  - **Assobio do Turbo** e **espirro (Blow-Off Valve)** ao trocar marcha ou soltar o acelerador em alta.
  - Efeitos sonoros de **Nitro**, **pneu cantando no Drift**, **Raspão** e **Colisão** — sem precisar baixar arquivos `.mp3`.
- **Tudo da Versão 2 mantido:** 4 Cidades (Tóquio Neon, Miami Sunset, Canyon Route 66, Alpes Neve), 3 tipos de pista, 6 carros prontos + 3 slots `.glb` + botão Girar 90° e **Modo Velocidade Infinita** com contador Mach.

## Como publicar no GitHub Pages
1. Extraia o `.zip` e suba `index.html`, `README.md` e a pasta `assets/` no seu repositório do GitHub.
2. Em **Settings > Pages**, selecione a branch `main` (`/root`) e salve.
3. Abra o link gerado no navegador do celular e toque em qualquer botão para liberar o áudio.
