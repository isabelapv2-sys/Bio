<?xml version="1.0" encoding="UTF-8"?>
<mxfile host="app.diagrams.net" modified="2025-10-14T00:00:00.000Z" agent="5.0 (compatible)" etag="Z" version="20.3.5" type="device">
  <diagram id="page1" name="Diagrama 1 - Residuos & Bioinsumos">
    <mxGraphModel dx="1200" dy="780" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="827" pageHeight="1169" math="0" shadow="0">
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>

        <!-- Recepción y Separación (brown) -->
        <mxCell id="r1" value="<b>Nombre:</b> Recepción y Separación de Residuos&#10;<br/><b>Descripción:</b> Clasificación sólido/líquido; pesaje.&#10;<br/><b>Condiciones:</b> Área techada, piso impermeable.&#10;<br/><b>Insumos:</b> Pulpa café, residuos cocina, estiércol.&#10;<br/><b>Productos:</b> Fracciones Sólidos/Líquidos.&#10;<br/><b>Disp. espacio:</b> 8–12 m².&#10;<br/><b>Cierre:</b> Envía a biodigestor/compost." style="rounded=1;whiteSpace=wrap;html=1;fillColor=#D9C4A6;strokeColor=#8B6B4A;fontSize=10;fontStyle=1;" vertex="1" parent="1">
          <mxGeometry x="40" y="80" width="220" height="160" as="geometry"/>
        </mxCell>

        <!-- Biodigestor (green) -->
        <mxCell id="r2" value="<b>Nombre:</b> Digestión Anaeróbica (Biodigestor)&#10;<br/><b>Descripción:</b> Biogás + Digestato.&#10;<br/><b>Condiciones:</b> HRT 20–40d; pH 6.8–7.5; T ideal 30–37°C (aislar).&#10;<br/><b>Insumos:</b> Estiércol porcino/bovino.&#10;<br/><b>Productos:</b> Biogás, Digestato.&#10;<br/><b>Disp. espacio:</b> 10–20 m².&#10;<br/><b>Cierre:</b> Digestato → Compost/ Biol." style="rounded=1;whiteSpace=wrap;html=1;fillColor=#CFEAD4;strokeColor=#4B8B57;fontSize=10;fontStyle=1;" vertex="1" parent="1">
          <mxGeometry x="300" y="40" width="240" height="180" as="geometry"/>
        </mxCell>

        <!-- Compostaje (brown) -->
        <mxCell id="r3" value="<b>Nombre:</b> Compostaje Aeróbico Estructurado&#10;<br/><b>Descripción:</b> Volteo, fase termófila.&#10;<br/><b>Condiciones:</b> Humedad 50–60%; T interna 55–65°C; 45–90d.&#10;<br/><b>Insumos:</b> Pulpa, bagazo, estiércol sólido, digestato.&#10;<br/><b>Productos:</b> Compost maduro.&#10;<br/><b>Disp. espacio:</b> 25–40 m².&#10;<br/><b>Cierre:</b> Aplicación al suelo." style="rounded=1;whiteSpace=wrap;html=1;fillColor=#D9C4A6;strokeColor=#8B6B4A;fontSize=10;fontStyle=1;" vertex="1" parent="1">
          <mxGeometry x="300" y="260" width="260" height="180" as="geometry"/>
        </mxCell>

        <!-- Producción de Biol (blue) -->
        <mxCell id="r4" value="<b>Nombre:</b> Producción de Biol&#10;<br/><b>Descripción:</b> Fermentación líquida (bioestimulante).&#10;<br/><b>Condiciones:</b> 7–20d; T 20–32°C; pH 3.5–5.&#10;<br/><b>Insumos:</b> Suero, melaza, ceniza, digestato.&#10;<br/><b>Productos:</b> Biol líquido.&#10;<br/><b>Disp. espacio:</b> 4–6 m².&#10;<br/><b>Cierre:</b> Aplicación foliar/fertirriego." style="rounded=1;whiteSpace=wrap;html=1;fillColor=#D7EAFB;strokeColor=#4A78A9;fontSize=10;fontStyle=1;" vertex="1" parent="1">
          <mxGeometry x="620" y="40" width="220" height="160" as="geometry"/>
        </mxCell>

        <!-- Aplicación a Cultivos (green) -->
        <mxCell id="r5" value="<b>Nombre:</b> Aplicación a Cultivos&#10;<br/><b>Descripción:</b> Fertirriego y enmiendas con compost y biol.&#10;<br/><b>Condiciones:</b> Compost 2–5 t/ha; Biol dil. 1:10–1:50.&#10;<br/><b>Insumos:</b> Compost, Biol, Digestato diluido.&#10;<br/><b>Productos:</b> Suelo enriquecido, mayor vigor.&#10;<br/><b>Disp. espacio:</b> Parcelas de cultivo.&#10;<br/><b>Cierre:</b> Plantas → residuos → Recepción." style="rounded=1;whiteSpace=wrap;html=1;fillColor=#CFEAD4;strokeColor=#4B8B57;fontSize=10;fontStyle=1;" vertex="1" parent="1">
          <mxGeometry x="920" y="120" width="260" height="160" as="geometry"/>
        </mxCell>

        <!-- Connectors: horizontal -->
        <mxCell id="e1" value="Sólidos → Compostaje" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1" source="r1" target="r3">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e2" value="Líquidos / Estiércol → Biodigestor" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1" source="r1" target="r2">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e3" value="Digestato → Compostaje (humectación)" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1" source="r2" target="r3">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e4" value="Digestato diluido → Producción de Biol" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1" source="r2" target="r4">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e5" value="Compost maduro → Aplicación (kg/ha)" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1" source="r3" target="r5">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e6" value="Biol líquido → Aplicación foliar" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1" source="r4" target="r5">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <!-- Return arrow (vertical recta) from Application back to Reception -->
        <mxCell id="e7" value="Plantas → residuos → Recepción (cierre ciclo)" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#666666;fontSize=10;" edge="1" parent="1" source="r5" target="r1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

      </root>
    </mxGraphModel>
  </diagram>

  <!-- Diagram 2 -->
  <diagram id="page2" name="Diagrama 2 - Biorremediación & Control Biológico">
    <mxGraphModel dx="1200" dy="780" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="827" pageHeight="1169" math="0" shadow="0">
      <root>
        <mxCell id="0_2"/>
        <mxCell id="1_2" parent="0_2"/>

        <!-- Input block -->
        <mxCell id="i1" value="<b>Insumos:</b> Cenizas trapiche, cáscara cacao, cítricos, digestato" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#F5F5F5;strokeColor=#999999;fontSize=10;" vertex="1" parent="1_2">
          <mxGeometry x="40" y="80" width="220" height="80" as="geometry"/>
        </mxCell>

        <!-- Silicio (brown -> output but process green?) show as process green? we'll use green for bioprocess? but silicio from ash -> blue? We'll color process green -->
        <mxCell id="s1" value="<b>Producción de Silicio Soluble</b>&#10;<br/><b>Descripción:</b> Lixiviación de ceniza para obtener silicato.&#10;<br/><b>Condiciones:</b> rel ceniza:agua 1:5–1:10; 12–48 h; T 40–70°C.&#10;<br/><b>Disp. espacio:</b> 4–6 m².&#10;<br/><b>Cierre:</b> residuos sólidos → Compost (D1)." style="rounded=1;whiteSpace=wrap;html=1;fillColor=#CFEAD4;strokeColor=#4B8B57;fontSize=10;fontStyle=1;" vertex="1" parent="1_2">
          <mxGeometry x="300" y="40" width="260" height="160" as="geometry"/>
        </mxCell>

        <!-- Hongos antagonistas (green) -->
        <mxCell id="s2" value="<b>Producción de Hongos Antagonistas</b>&#10;<br/><b>Descripción:</b> Fermentación sólida (Trichoderma/Beauveria).&#10;<br/><b>Condiciones:</b> 7–14d; 25–28°C; humedad 60–70%.&#10;<br/><b>Disp. espacio:</b> 6–12 m².&#10;<br/><b>Cierre:</b> sustrato agotado → compost." style="rounded=1;whiteSpace=wrap;html=1;fillColor=#CFEAD4;strokeColor=#4B8B57;fontSize=10;fontStyle=1;" vertex="1" parent="1_2">
          <mxGeometry x="300" y="240" width="260" height="160" as="geometry"/>
        </mxCell>

        <!-- Trampas etológicas (brown/blue) -->
        <mxCell id="s3" value="<b>Control Broca – Trampas Etológicas</b>&#10;<br/><b>Descripción:</b> Fermentación de cítricos para atrayente (alcoholes volátiles).&#10;<br/><b>Condiciones:</b> 7–15d; 20–30°C.&#10;<br/><b>Disp. espacio:</b> 4 m² banco + puntos en cafetal.&#10;<br/><b>Cierre:</b> cáscaras procesadas → compost." style="rounded=1;whiteSpace=wrap;html=1;fillColor=#D9C4A6;strokeColor=#8B6B4A;fontSize=10;fontStyle=1;" vertex="1" parent="1_2">
          <mxGeometry x="620" y="40" width="240" height="140" as="geometry"/>
        </mxCell>

        <!-- Chlorella (blue) -->
        <mxCell id="s4" value="<b>Producción de Chlorella</b>&#10;<br/><b>Descripción:</b> Fotobiorreactor / estanque.&#10;<br/><b>Condiciones:</b> digestato diluido 1:10–1:50; pH 7–8; 5–14d.&#10;<br/><b>Disp. espacio:</b> 6–10 m².&#10;<br/><b>Cierre:</b> agua tratada → compost; biomasa → aplicación." style="rounded=1;whiteSpace=wrap;html=1;fillColor=#D7EAFB;strokeColor=#4A78A9;fontSize=10;fontStyle=1;" vertex="1" parent="1_2">
          <mxGeometry x="620" y="220" width="240" height="160" as="geometry"/>
        </mxCell>

        <!-- Aplicación integrada (green) -->
        <mxCell id="s5" value="<b>Aplicación Integrada de Biocontroladores</b>&#10;<br/><b>Descripción:</b> Calendario y mezcla: silicato, Trichoderma, Chlorella y trampas.&#10;<br/><b>Condiciones:</b> test compatibilidad; evitar mezclar vivos con alcalinos.&#10;<br/><b>Disp. espacio:</b> tanque de mezcla 4–6 m².&#10;<br/><b>Cierre:</b> residuos tratados → Compost (D1)." style="rounded=1;whiteSpace=wrap;html=1;fillColor=#CFEAD4;strokeColor=#4B8B57;fontSize=10;fontStyle=1;" vertex="1" parent="1_2">
          <mxGeometry x="960" y="120" width="260" height="180" as="geometry"/>
        </mxCell>

        <!-- Connectors -->
        <mxCell id="e21" value="Cenizas → Lixiviación" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1_2" source="i1" target="s1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e22" value="Cáscara cacao → Sustrato" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1_2" source="i1" target="s2">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e23" value="Cítricos → Fermentación atrayente" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1_2" source="i1" target="s3">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e24" value="Digestato → Medio Chlorella" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1_2" source="i1" target="s4">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e25" value="Silicato / Trichoderma / Chlorella / Trampas → Aplicación" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1_2" source="s1" target="s5">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e26" value="" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1_2" source="s2" target="s5">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e27" value="" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1_2" source="s3" target="s5">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e28" value="" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1_2" source="s4" target="s5">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <!-- Return arrows: straight verticals to Compost (represented as concept returning to Diag1) -->
        <mxCell id="e29" value="Remanentes → Compost (Diag1)" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#666666;fontSize=10;" edge="1" parent="1_2" source="s1" target="i1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

      </root>
    </mxGraphModel>
  </diagram>

  <!-- Diagram 3 -->
  <diagram id="page3" name="Diagrama 3 - Subproductos & Perfil de Café">
    <mxGraphModel dx="1200" dy="780" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="827" pageHeight="1169" math="0" shadow="0">
      <root>
        <mxCell id="0_3"/>
        <mxCell id="1_3" parent="0_3"/>

        <!-- Entrada subproductos -->
        <mxCell id="in3" value="<b>Entradas:</b> Bagazo 40kg, Pulpa café, Cáscara cacao, Cítricos" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#F5F5F5;strokeColor=#999999;fontSize=10;" vertex="1" parent="1_3">
          <mxGeometry x="40" y="80" width="240" height="90" as="geometry"/>
        </mxCell>

        <!-- Bioenriquecimiento bagazo -->
        <mxCell id="b1" value="<b>Bioenriquecimiento de Bagazo</b>&#10;<br/><b>Descripción:</b> Pretratamiento con Penicillium para predigerir lignocelulosa.&#10;<br/><b>Condiciones:</b> 7–14d; humedad 50–65%; 25–30°C (control).&#10;<br/><b>Disp. espacio:</b> 4–8 m².&#10;<br/><b>Cierre:</b> Bagazo → Compost (D1)." style="rounded=1;whiteSpace=wrap;html=1;fillColor=#D9C4A6;strokeColor=#8B6B4A;fontSize=10;fontStyle=1;" vertex="1" parent="1_3">
          <mxGeometry x="320" y="40" width="260" height="160" as="geometry"/>
        </mxCell>

        <!-- Producción de Penicillium (cítricos) -->
        <mxCell id="b2" value="<b>Producción de Penicillium</b>&#10;<br/><b>Descripción:</b> Fermentación en cajones con cítricos para inoculante.&#10;<br/><b>Condiciones:</b> 5–10d; 20–28°C; humedad 55–65%.&#10;<br/><b>Disp. espacio:</b> 3–6 m².&#10;<br/><b>Cierre:</b> Residuos → Compost." style="rounded=1;whiteSpace=wrap;html=1;fillColor=#CFEAD4;strokeColor=#4B8B57;fontSize=10;fontStyle=1;" vertex="1" parent="1_3">
          <mxGeometry x="320" y="240" width="260" height="160" as="geometry"/>
        </mxCell>

        <!-- Lixiviación cacao -->
        <mxCell id="b3" value="<b>Lixiviación de Cáscara de Cacao</b>&#10;<br/><b>Descripción:</b> Maceración acuosa para extraer teobromina/fenoles.&#10;<br/><b>Condiciones:</b> 24–72h; 1:5 relación; T ambiente.&#10;<br/><b>Disp. espacio:</b> 2–4 m².&#10;<br/><b>Cierre:</b> Residuos → Compost." style="rounded=1;whiteSpace=wrap;html=1;fillColor=#D7EAFB;strokeColor=#4A78A9;fontSize=10;fontStyle=1;" vertex="1" parent="1_3">
          <mxGeometry x="640" y="40" width="240" height="140" as="geometry"/>
        </mxCell>

        <!-- Fermentación Saccharomyces para perfil de taza -->
        <mxCell id="b4" value="<b>Mejora Perfil de Taza (Saccharomyces)</b>&#10;<br/><b>Descripción:</b> Fermentación controlada de pulpa para aroma/acidez.&#10;<br/><b>Condiciones:</b> 12–48h; 20–28°C; agitación controlada.&#10;<br/><b>Disp. espacio:</b> 8–12 m².&#10;<br/><b>Cierre:</b> Pulpa pos-fermentación → Compost." style="rounded=1;whiteSpace=wrap;html=1;fillColor=#D9C4A6;strokeColor=#8B6B4A;fontSize=10;fontStyle=1;" vertex="1" parent="1_3">
          <mxGeometry x="640" y="220" width="260" height="160" as="geometry"/>
        </mxCell>

        <!-- Connectors -->
        <mxCell id="c1" value="Bagazo 40 kg → Pretratamiento" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1_3" source="in3" target="b1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="c2" value="Cítricos → Producción Penicillium" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1_3" source="in3" target="b2">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="c3" value="Cáscara cacao → Lixiviación" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1_3" source="in3" target="b3">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="c4" value="Pulpa café → Fermentación Saccharomyces" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#888888;fontSize=10;" edge="1" parent="1_3" source="in3" target="b4">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <!-- Returns: straight vertical arrows back to Compost/Recepción -->
        <mxCell id="c5" value="Bagazo bioenr. → Compost (D1)" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#666666;fontSize=10;" edge="1" parent="1_3" source="b1" target="in3">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="c6" value="Residuos cajones → Compost" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#666666;fontSize=10;" edge="1" parent="1_3" source="b2" target="in3">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="c7" value="Residuos cacao → Compost" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#666666;fontSize=10;" edge="1" parent="1_3" source="b3" target="in3">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="c8" value="Pulpa pos-fermentación → Compost" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;strokeColor=#666666;fontSize=10;" edge="1" parent="1_3" source="b4" target="in3">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
