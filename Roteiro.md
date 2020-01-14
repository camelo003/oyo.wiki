# Roteiro do primeiro protótipo, o que acontece:

1. Tela com logos de introdução;

2. Menu com ilustração do personagem + a opção 'Início'

*jogador seleciona a opção 'início'*

3. Cutscene de dois amigos conversando (plano - contraplano) o seguinte diálogo.

  Amigo 1:
    Eu gostaria de dar uma olhada!

  Amigo 2:
    Não está pronto ainda, mas acho que dá pra ter uma ideia.

  Amigo 2 entrega disquete para amigo 1.

  Amigo 1 em casa coloca o disquete no computador e olha para a tela.

4. Visão topdown. Personagem trabalha em sua oficina quando cai sozinho por conta de um barulho e tremor repentino. Personagem diz para si mesmo:

   -- É melhor eu ir ver o que foi isso.

Nesse momento o jogador tem o controle sobre o personagem. É possível interagir com alguns objetos da oficina que disparam as seguintes falas do personagem:

  -- Essa é minha oficina.
  -- Precisarei de mais peças para terminar isso.
  -- Se pelo menos eu saísse lá fora pra ver o que aconteceu...

5. Visão topdown, agora do lado de fora de uma pequena oficina que fica na lateral de uma casa. A casa no entanto está com a frente destruída e um robô desligado e fumegante, parcialmente enfiado em um buraco na fachada. A casa está cercada por uma fita de isolamento e um guarda está parado na frente. Ao interagir com o guarda ocorre o diálogo:

_**/// Aqui fico pensando, será que não é interessante o jogador sair da casa e já cair dentro de uma batalha com essa criatura, pra tentarmos fisgar o jogador pela ação antes de inserirmos muitos textos pra ele ler? Nesse caso acho que se ele perder já tacamos um game over, e pra vencer talvez já deixar bem óbvio que da pra resolver de duas formas. ///**_

  Personagem:
    O que foi isso!?

  Guarda:
    Mais um dos robôs da prefeitura. Deve ter dado problema de novo. É o terceiro só essa semana.

_**/// Aí acho que fica interessante talvez o guarda falar que criaturas estranhas vindas de longe tem invadido o vilarejo, e voltamos pro conflito ali de alguém ficar e outro ir avisar o prefeito.///**_

  Personagem:
    Mas hoje é terça-feira!

  Guarda:
    Pois é...

  Personagem:
    Eu preciso entrar e ver como estão as minhas coisas!

  Guarda:
    Ah, então é você que mora aqui. Dureza hein. E qual é o seu nome?

Corta para uma tela onde é possível escolher letras para escrever o nome, entretanto quando o jogador escolhe a terceira letra volta para o diálogo

  Guarda:
    [As três letras escolhidas]!? Como se pronuncia?

  Personagem:
    É claro que meu nome não é [as três letras escolhidas]! Meu nome é...

Corta novamente para a tela de seleção de letras, mas agora com um aviso "Apenas 3 letras". Após jogador escolher 3 letras aparece uma caixa de confirmação "Seu nome é [novas 3 letras escolhidas]?". Quando confirmado volta para o diálogo:

  Guarda:
    Olha [novo nome escolhido], eu sei como você está se sentindo. Eu já passei por isso muitas vezes.

_**///achei genial a limitação pro nome.///**_

  Personagem:
    Um robô da prefeitura já destruiu a sua casa?

  Guarda:
    Não, e ainda bem. Eu quis dizer que já isolei a área de muitos acidentes. E posso garantir  ninguém vai entrar antes dos peritos terminarem a investigação.

  Personagem:
    E quanto tempo isso leva?

  Guarda:
    Depois de requisitado, 3 dias.

  Personagem:
    E quem requisitou isso?

  Guarda:
    Por enquanto ninguém. Você sabe que o acidente acabou de acontecer né? Enfim, eu mesmo poderia ir lá, mas preciso ficar aqui garantindo que ninguém entre. A não ser os peritos. Você entendeu!

  Personagem:
    Mas como os peritos vão chegar se você não for fazer a requisição.

  Guarda:
    É, mas então... Quem vai garantir que ninguém entre antes dos peritos se eu não ficar aqui? Parece que temos mais uma daquelas situações "galinha-ovo"... Já sei! Porque você não vai até a prefeitura, chama um outro guarda para que possa ficar aqui no meu lugar, assim eu posso ir até a prefeitura e fazer a requisição?

  Personagem:
    Não seria mais fácil se eu mesmo fizesse essa requisição?

  Guarda:
    Sabe que eu não tinha pensado nisso. Não é má ideia...

  Personagem:
    E quem pode me ajudar a fazer essa requisição na prefeitura?

  Guarda:
    O prefeito!

  Personagem:
    ...

Jogador volta a ter controle sobre o personagem. Caso fale com o guarda novamente verá a seguinte fala:

  Guarda:
    A propósito, eu me chamo Carlos.

Caso tente voltar para a oficina Personagem diz para si mesmo:

  Personagem:
    É melhor eu ir até a prefeitura tentar resolver isso.

Ao sair da área em direção a prefeitura o personagem sai de quadro e vemos o guarda dizer para si mesmo:

  Guarda:
    Não tive tempo de avisá-lo sobre os esqueletos.

6. Transição para a batalha com efeito + trilha de batalha (estilo Pokemon Red/Blue/Yellow de Gameboy).

7. Visão de batalha "over the shoulder" onde vemos o personagem num 3/4 de costas encarando o inimigo de 3/4, um esqueleto segurando uma gaiola com um sapo dentro. Personagem diz:

  Personagem:
    De novo não... Olha, agora não é uma boa hora. Eu tenho que resolver umas questões na pre-

  Esqueleto (interrompe):
    Grraah...

Esqueleto ataca, removendo 1 coração (de 5) do marcador da vida do personagem.

  Personagem:
    Ok...

Nesse momento inicia a batalha e é o turno do personagem. Surgem 3 opções em um menu ao lado do personagem: *atacar* *desmontar* e *fugir*

> Caso o jogador escolha *atacar* o personagem ataca o esqueleto com seu chave de grifo e remove 1 coração (de 3) do esqueleto. Em seguida o esqueleto volta a atacar. Retorna para o início da batalha.

> Caso o jogador escolha *desmontar* o jogador precisará escolher qual parte desmontável do inimigo ele vai desmontar. No caso só haverá uma, a porta da gaiola. Depois de desmontada a porta se abre o sapo pula pra fora, ficando a frente do esqueleto. Feito isso, no próximo ataque do esqueleto ele pisa em cima do sapo e escorrega, o que lhe faz cair no chão e desmontar.
>
>  Jogador:
>    Eita.
>
>  Caixa de texto informa "Você encontrou uma peça".
>
> Quando derrotado dessa forma o esqueleto não voltará a aparecer em encontros aleatórios no trajeto entra a casa do personagem e a cidade. Segue para etapa 10.

> Casos os corações do inimigo se esgotem a batalha terminará. Segue para etapa 9.

> Caso os corações do personagem se esgotam a batalha terminará. Segue para etapa 8.

8. Visão topdown, personagem está novamente na frente do guarda, em frente sua casa destruída e cercada.

  Personagem:
    O que aconteceu?

  Guarda:
    Eu tive que te arrastar até aqui. Encontrei você desmaiado no caminho pra cidade com um esqueleto revirando as suas coisas. Aliás esqueci de te contar, mas tem esqueletos no caminho até a cidade.

  Personagem:
    Deu pra notar. Perai! Quem ficou olhando impedindo que entrassem na casa enquanto foi me buscar!?

  Guarda:
    Aaahh... Um amigo meu passou por aqui e eu pedi pra ele ficar de guarda enquanto eu te buscava.

  Personagem:
    E qual é o nome desse seu amigo?!

  Guarda:
    Eh... Centi! Aliás, de nada por ter potencialmente salvo a sua vida.

Jogador agora tem o controle sobre o personagem que está novamente em frente a sua casa.

