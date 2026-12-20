# Templates draw.io

## Esqueleto mínimo

```xml
<mxfile host="app.diagrams.net">
  <diagram id="fluxo-criar-proposta" name="Criar proposta">
    <mxGraphModel dx="1200" dy="800" grid="1" gridSize="10" guides="1" tooltips="1"
                  connect="1" arrows="1" fold="1" page="1" pageScale="1"
                  pageWidth="1169" pageHeight="827" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <!-- células do diagrama aqui -->
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

## Estilos prontos

| Uso | `style` |
|---|---|
| Início/fim | `ellipse;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#666666;` |
| Passo | `rounded=1;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;` |
| Decisão | `rhombus;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;` |
| Adapter entrada | `rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;` |
| Adapter saída | `rounded=1;whiteSpace=wrap;html=1;fillColor=#e1d5e7;strokeColor=#9673a6;` |
| Banco de dados | `shape=cylinder3;whiteSpace=wrap;html=1;boundedLbl=1;size=15;fillColor=#f8cecc;strokeColor=#b85450;` |
| Fila/tópico | `shape=mxgraph.aws4.queue;html=1;fillColor=#f8cecc;strokeColor=#b85450;` (ou `shape=process;` se o shape não renderizar) |
| Hexágono | `shape=hexagon;perimeter=hexagonPerimeter2;whiteSpace=wrap;html=1;size=0.25;fillColor=#d5e8d4;strokeColor=#82b366;verticalAlign=top;fontStyle=1;` |
| Aresta padrão | `edgeStyle=orthogonalEdgeStyle;rounded=1;html=1;endArrow=block;endFill=1;` |
| Aresta de erro | `edgeStyle=orthogonalEdgeStyle;rounded=1;html=1;endArrow=block;endFill=1;strokeColor=#b85450;fontColor=#b85450;` |
| Resposta (sequência) | `html=1;endArrow=open;dashed=1;` |
| Lifeline | `shape=umlLifeline;perimeter=lifelinePerimeter;whiteSpace=wrap;html=1;container=1;collapsible=0;recursiveResize=0;outlineConnect=0;size=40;` |
| Ativação | `html=1;points=[];perimeter=orthogonalPerimeter;` |
| Frame alt/opt | `shape=umlFrame;whiteSpace=wrap;html=1;width=60;height=25;` |

## Exemplo — fluxograma

```xml
<mxCell id="inicio" value="Cliente solicita proposta" style="ellipse;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#666666;" vertex="1" parent="1">
  <mxGeometry x="320" y="40" width="160" height="60" as="geometry" />
</mxCell>
<mxCell id="consulta-limite" value="Consultar limite&lt;br&gt;(ConsultarLimitePort)" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;" vertex="1" parent="1">
  <mxGeometry x="320" y="140" width="160" height="60" as="geometry" />
</mxCell>
<mxCell id="decide-limite" value="Limite suficiente?" style="rhombus;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;" vertex="1" parent="1">
  <mxGeometry x="330" y="240" width="140" height="90" as="geometry" />
</mxCell>
<mxCell id="aprova" value="Aprovar e salvar proposta" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;" vertex="1" parent="1">
  <mxGeometry x="320" y="380" width="160" height="60" as="geometry" />
</mxCell>
<mxCell id="recusa" value="Recusar: LIMITE_INSUFICIENTE" style="ellipse;whiteSpace=wrap;html=1;fillColor=#f8cecc;strokeColor=#b85450;" vertex="1" parent="1">
  <mxGeometry x="560" y="255" width="180" height="60" as="geometry" />
</mxCell>

<mxCell id="e1" style="edgeStyle=orthogonalEdgeStyle;rounded=1;html=1;endArrow=block;endFill=1;" edge="1" parent="1" source="inicio" target="consulta-limite">
  <mxGeometry relative="1" as="geometry" />
</mxCell>
<mxCell id="e2" style="edgeStyle=orthogonalEdgeStyle;rounded=1;html=1;endArrow=block;endFill=1;" edge="1" parent="1" source="consulta-limite" target="decide-limite">
  <mxGeometry relative="1" as="geometry" />
</mxCell>
<mxCell id="e3" value="Sim" style="edgeStyle=orthogonalEdgeStyle;rounded=1;html=1;endArrow=block;endFill=1;" edge="1" parent="1" source="decide-limite" target="aprova">
  <mxGeometry relative="1" as="geometry" />
</mxCell>
<mxCell id="e4" value="Não" style="edgeStyle=orthogonalEdgeStyle;rounded=1;html=1;endArrow=block;endFill=1;strokeColor=#b85450;fontColor=#b85450;" edge="1" parent="1" source="decide-limite" target="recusa">
  <mxGeometry relative="1" as="geometry" />
</mxCell>
```

## Exemplo — sequência (trecho)

Lifelines a cada 180px no eixo X, mensagens a cada 50px no eixo Y.
As mensagens ligam lifelines usando pontos explícitos.

```xml
<mxCell id="ll-controller" value="PropostaController" style="shape=umlLifeline;perimeter=lifelinePerimeter;whiteSpace=wrap;html=1;container=1;collapsible=0;recursiveResize=0;outlineConnect=0;size=40;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1">
  <mxGeometry x="200" y="40" width="140" height="500" as="geometry" />
</mxCell>
<mxCell id="ll-usecase" value="CriarPropostaService" style="shape=umlLifeline;perimeter=lifelinePerimeter;whiteSpace=wrap;html=1;container=1;collapsible=0;recursiveResize=0;outlineConnect=0;size=40;fillColor=#d5e8d4;strokeColor=#82b366;" vertex="1" parent="1">
  <mxGeometry x="380" y="40" width="140" height="500" as="geometry" />
</mxCell>
<mxCell id="m1" value="executar(CriarPropostaCommand)" style="html=1;verticalAlign=bottom;endArrow=block;endFill=1;" edge="1" parent="1">
  <mxGeometry relative="1" as="geometry">
    <mxPoint x="270" y="120" as="sourcePoint" />
    <mxPoint x="450" y="120" as="targetPoint" />
  </mxGeometry>
</mxCell>
<mxCell id="m2" value="Proposta" style="html=1;verticalAlign=bottom;endArrow=open;dashed=1;" edge="1" parent="1">
  <mxGeometry relative="1" as="geometry">
    <mxPoint x="450" y="420" as="sourcePoint" />
    <mxPoint x="270" y="420" as="targetPoint" />
  </mxGeometry>
</mxCell>
```

> Em sequência, o `x` de cada mensagem é o centro da lifeline (`x + width/2`).

## Exemplo — visão hexagonal (posições sugeridas)

- Hexágono da aplicação: `x=400 y=120 w=420 h=360`.
- Retângulo do domínio dentro dele: `x=510 y=230 w=200 h=140`.
- Portas de entrada: pequenos retângulos colados na borda esquerda do hexágono (`x≈420`).
- Portas de saída: colados na borda direita (`x≈740`).
- Adapters de entrada: coluna em `x=160`; adapters de saída: coluna em `x=900`.
- Sistemas externos: colunas em `x=-80` (clientes) e `x=1120` (Mongo, Kafka, APIs).
