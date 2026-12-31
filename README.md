# 🎯 Na Mosca!

Jogo de "carta na testa" para navegador, feito para jogar em família ou entre amigos, na mesma sala ou por chamada no Discord. Não precisa instalar nada: cada pessoa abre o link no celular, tablet ou computador.

Cada jogador tem uma palavra "na testa" que todos veem, menos ele. Com perguntas de sim ou não, o objetivo é descobrir qual é.

**Versão atual:** 2.2

**Jogar:** `https://SEU-USUARIO.github.io/na-mosca/`

## Como jogar

1. Digite a senha do grupo e seu apelido.
2. Crie uma sala, ou entre em uma pela lista de salas abertas, pelo código de 4 letras ou pelo link de convite.
3. O anfitrião escolhe as opções e começa a partida (de 2 a 8 jogadores).
4. Na sua vez, pergunte em voz alta. Os outros respondem só **sim** ou **não**.
5. Para chutar, toque em uma carta e confirme. **O chute só vale na sua vez.** Quem erra volta na próxima rodada.
6. Fora da sua vez, toque nas cartas para riscar o que já descartou.

## Opções da partida

| Opção | Escolhas |
|---|---|
| Vez | Uma pergunta por vez, ou várias perguntas até o tempo acabar |
| Nível | Fácil (90 s), Médio (60 s), Difícil (40 s). As palavras também mudam |
| Rodadas | 1, 3, 5, 7 ou 10 |
| Temas | Um ou mais, sorteados a cada rodada, ou Aleatório (mistura todos) |
| Modo demonstração | Começa com 1 jogador e não tem limite de tempo |

O anfitrião também pode reiniciar o tempo, pular a vez e encerrar a rodada.

## Pontuação

| Ordem do acerto | 1º | 2º | 3º | 4º | 5º em diante |
|---|---|---|---|---|---|
| Pontos | 100 | 80 | 70 | 60 | 50 |

Cada vez que o jogador passa sem chutar (ou o tempo acaba), ele perde 10% dos pontos daquela rodada, até o mínimo de 40%. No fim, um pódio mostra a classificação.

## Temas

São 19 temas, com cerca de 2.900 palavras divididas por nível: animais, filmes, famosos no Brasil, bíblico, comidas, profissões, objetos, esportes, lugares, música, países, cidades do Brasil, frutas e verduras, transportes, roupas, natureza, personagens, tecnologia e brincadeiras.

Em **Configurar temas** dá para criar listas próprias ou copiar um tema do jogo e editar. Os temas criados ficam salvos no navegador de quem os criou.

## Tecnologia

- Um único arquivo `index.html`, com HTML, CSS e JavaScript puro, sem etapa de build
- [Firebase Realtime Database](https://firebase.google.com/docs/database) para sincronizar os aparelhos
- Sons pela Web Audio API
- Hospedagem no GitHub Pages

## Como publicar sua própria cópia

### 1. Firebase

1. Crie um projeto em [console.firebase.google.com](https://console.firebase.google.com).
2. Crie um **Realtime Database** em modo bloqueado.
3. Em **Regras**, publique:

```json
{
  "rules": {
    "salas": { "$code": { ".read": true, ".write": true } },
    "abertas": { ".read": true, "$code": { ".write": true } }
  }
}
```

4. Adicione um app **Web** e substitua o bloco `firebaseConfig` no `index.html` pelo seu.

### 2. GitHub Pages

1. Envie o `index.html` para um repositório público.
2. Em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.

### Modo de teste (sem Firebase)

Troque o bloco por `const firebaseConfig = null;` e abra o arquivo em várias abas do mesmo navegador.

## Segurança e privacidade

- A chave `apiKey` do Firebase identifica o projeto e pode ficar no código, desde que restrita às APIs do Firebase. Não habilite a API do Gemini nessa chave.
- As regras acima não exigem login: quem tiver acesso ao jogo ou ao banco pode ler e alterar salas, inclusive ver as cartas. Serve para partidas entre conhecidos.
- Não use dados pessoais ou sensíveis em apelidos e temas.

## Limitações conhecidas

- Não há chat de voz: joguem juntos ou usem uma chamada.
- O aviso de jogador desconectado pode demorar cerca de um minuto.

## Autor

Gerson Domingues. Desenvolvido com o apoio do Claude, da Anthropic.
