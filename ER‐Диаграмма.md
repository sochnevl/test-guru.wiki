<mxfile host="app.diagrams.net" modified="2023-10-17T17:36:42.138Z" agent="Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/117.0.0.0 Safari/537.36" etag="khMsIw8EEJW7cJlwU3Rx" version="22.0.4" type="device">
  <diagram name="Страница — 1" id="uRjPBfsZwvf6anSQwPju">
    <mxGraphModel dx="1133" dy="942" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="2336" pageHeight="1654" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <mxCell id="df-qllOt6UcUaoWPTu8M-1" value="USER" style="rounded=1;whiteSpace=wrap;html=1;" vertex="1" parent="1">
          <mxGeometry x="410" y="370" width="120" height="60" as="geometry" />
        </mxCell>
        <mxCell id="df-qllOt6UcUaoWPTu8M-2" value="TESTSUSER" style="rounded=1;whiteSpace=wrap;html=1;" vertex="1" parent="1">
          <mxGeometry x="580" y="370" width="120" height="60" as="geometry" />
        </mxCell>
        <mxCell id="df-qllOt6UcUaoWPTu8M-3" value="TEST" style="rounded=1;whiteSpace=wrap;html=1;" vertex="1" parent="1">
          <mxGeometry x="750" y="370" width="120" height="60" as="geometry" />
        </mxCell>
        <mxCell id="df-qllOt6UcUaoWPTu8M-4" value="CATEGORY" style="rounded=1;whiteSpace=wrap;html=1;" vertex="1" parent="1">
          <mxGeometry x="930" y="370" width="120" height="60" as="geometry" />
        </mxCell>
        <mxCell id="df-qllOt6UcUaoWPTu8M-5" value="QUESTION" style="rounded=1;whiteSpace=wrap;html=1;" vertex="1" parent="1">
          <mxGeometry x="750" y="480" width="120" height="60" as="geometry" />
        </mxCell>
        <mxCell id="df-qllOt6UcUaoWPTu8M-6" value="ANSWER" style="rounded=1;whiteSpace=wrap;html=1;" vertex="1" parent="1">
          <mxGeometry x="750" y="590" width="120" height="60" as="geometry" />
        </mxCell>
        <mxCell id="df-qllOt6UcUaoWPTu8M-16" value="" style="edgeStyle=entityRelationEdgeStyle;fontSize=12;html=1;endArrow=ERzeroToMany;startArrow=ERmandOne;rounded=0;entryX=0;entryY=0.5;entryDx=0;entryDy=0;" edge="1" parent="1">
          <mxGeometry width="100" height="100" relative="1" as="geometry">
            <mxPoint x="530" y="399.7" as="sourcePoint" />
            <mxPoint x="580" y="399.7" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="df-qllOt6UcUaoWPTu8M-17" value="" style="edgeStyle=entityRelationEdgeStyle;fontSize=12;html=1;endArrow=ERzeroToMany;startArrow=ERmandOne;rounded=0;entryX=1;entryY=0.5;entryDx=0;entryDy=0;exitX=0;exitY=0.5;exitDx=0;exitDy=0;" edge="1" parent="1" source="df-qllOt6UcUaoWPTu8M-3" target="df-qllOt6UcUaoWPTu8M-2">
          <mxGeometry width="100" height="100" relative="1" as="geometry">
            <mxPoint x="570" y="490" as="sourcePoint" />
            <mxPoint x="620" y="490" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="df-qllOt6UcUaoWPTu8M-19" value="" style="edgeStyle=entityRelationEdgeStyle;fontSize=12;html=1;endArrow=ERoneToMany;startArrow=ERzeroToOne;rounded=0;exitX=0;exitY=0.5;exitDx=0;exitDy=0;entryX=1;entryY=0.5;entryDx=0;entryDy=0;" edge="1" parent="1" source="df-qllOt6UcUaoWPTu8M-4" target="df-qllOt6UcUaoWPTu8M-3">
          <mxGeometry width="100" height="100" relative="1" as="geometry">
            <mxPoint x="1030" y="480" as="sourcePoint" />
            <mxPoint x="930" y="470" as="targetPoint" />
            <Array as="points">
              <mxPoint x="870" y="400" />
              <mxPoint x="900" y="400" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="df-qllOt6UcUaoWPTu8M-27" value="" style="fontSize=12;html=1;endArrow=ERzeroToMany;startArrow=ERmandOne;rounded=0;exitX=0.5;exitY=1;exitDx=0;exitDy=0;entryX=0.5;entryY=0;entryDx=0;entryDy=0;" edge="1" parent="1" source="df-qllOt6UcUaoWPTu8M-3" target="df-qllOt6UcUaoWPTu8M-5">
          <mxGeometry width="100" height="100" relative="1" as="geometry">
            <mxPoint x="710" y="480" as="sourcePoint" />
            <mxPoint x="710" y="560" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="df-qllOt6UcUaoWPTu8M-29" value="" style="fontSize=12;html=1;endArrow=ERzeroToMany;startArrow=ERmandOne;rounded=0;exitX=0.5;exitY=1;exitDx=0;exitDy=0;entryX=0.5;entryY=0;entryDx=0;entryDy=0;" edge="1" parent="1">
          <mxGeometry width="100" height="100" relative="1" as="geometry">
            <mxPoint x="809.75" y="540" as="sourcePoint" />
            <mxPoint x="809.75" y="590" as="targetPoint" />
          </mxGeometry>
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>