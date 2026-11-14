# Suporte FDM removível

Use esta skill quando o suporte precisa sustentar uma saliência e deixar a parede lateral limpa. O tutorial ajusta a interface sob a saliência e a folga ao lado da parede de forma independente.

![Corte de uma saliência com a folga XY ao lado e a folga Z abaixo da peça](https://github.com/MoraesGil/Dedalo3Dskills/raw/refs/heads/main/assets/previews/suporte-removivel-3d.png)

*Ilustração conceitual. As dimensões estão fora de escala.*

> O suporte deixa marcas na lateral deste esquadro. Mantenha apoio sob a aba e prepare um 3MF editável.

1. Compare **3 e 5 camadas de interface superior**. Cinco podem melhorar o acabamento da face inferior e aumentar a aderência.
2. Use **uma altura de camada** como ponto de partida para a folga Z superior. No exemplo, o painel mostra 0,16 mm no topo e 0,20 mm na base.
3. Experimente **0 mm entre as linhas da interface superior** para formar uma superfície contínua. Preserve a folga Z acima dela.
4. Para afastar o suporte comum da parede, teste **0,60 mm de folga XY**. Confira no fatiamento se ainda há sustentação sob toda a região necessária.

O resultado é um 3MF que pode ser refatiado. Um teste com o material previsto permite avaliar a remoção, as marcas e o acabamento.

Em um cupom digital com aba, o Snapmaker Orca 2.4.1 gerou cinco camadas de interface. Mantendo os demais controles iguais, mudar o XY de 0,35 para 0,60 mm aumentou a folga calculada entre as bordas das linhas de 0,333 para 0,583 mm nas alturas de 5,00 e 5,16 mm. A medição considera a largura de extrusão declarada pelo fatiador.

**Se a função é firmar a peça com uma pequena presilha**, use o Prender3D. Escolha uma folga lateral própria para a parede fixa indicada. Exclua os 0,60 mm desse objeto e verifique se a presilha segura a peça e se solta inteira. [Guia do Prender3D](https://github.com/MoraesGil/Dedalo3Dskills/blob/main/skills/printing/prender-3d/README.pt-BR.md)

[Controles do fatiador e tempos do vídeo](SKILL.md) · [Tutorial original](https://www.instagram.com/reel/DfsvXJqxkfB/) · [Catálogo](https://github.com/MoraesGil/Dedalo3Dskills/blob/main/README.pt-BR.md)
