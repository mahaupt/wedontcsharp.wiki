Ein Node ist ein Punkt auf dem Spielfeld mit einem gewissen Radius. Sie werden im [NodeGrid](NodeGrid) in einem Raster über das Spielfeld angeordnet. Nodes speichern folgende Information:
node.worldPos - Weltkoordinaten der Node
node.gridPos - Gridkoordinate der Node
node.isWalkable - Node kann befahren werden: TRUE, ansonsten: FALSE
node.fCost
node.gCost
node.hCost - Wegkosten für den Pfadfinder
node.mineCost - Minenkosten für den Pfadfinder
node.parent - Nur im Pfadfinder benötigt