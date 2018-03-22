The current situation is that they are two concurrent architectures:
 1. building-server + Py3dTiles: a REST based architecture with just-in-time 3DTiles tile-set creation (format conversion) using pre-computed tiles  
 2. Py3dTiles + file-server: a file based (server through http) architecture using a pre-computed 3DTiles tile-set