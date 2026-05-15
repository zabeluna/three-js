# Three.js Sketchfab GLTF Demo

Projeto de exemplo para carregar um modelo 3D via `GLTFLoader` com `OrbitControls`, luz ambiente e direcional, handler de redimensionamento e loop de animação.

## Arquivos principais

- `index.html` — página web com canvas e imports de módulo.
- `main.js` — inicializa a cena, câmera, renderizador, controles, luzes, carregamento de modelo e animação.
- `models/sample-model.gltf` — modelo glTF de exemplo usado para demonstração.

## Funcionamento

- `GLTFLoader` carrega o arquivo `models/sample-model.gltf`.
- `OrbitControls` permite rotação, zoom e pan com mouse ou touch.
- Há uma luz ambiente (`AmbientLight`) e uma luz direcional (`DirectionalLight`).
- A cena é renderizada continuamente com `requestAnimationFrame`.
- O `resize` da janela atualiza a câmera e o renderizador.

## Como usar

1. Abra `index.html` em um servidor local ou use uma extensão que sirva arquivos estáticos.
2. Interaja com a cena usando o mouse ou touch:
   - arraste para rotacionar
   - roda do mouse para dar zoom
   - clique com o botão direito e arraste para fazer pan

## Modelo usado

Este repositório contém um modelo glTF de amostra (`models/sample-model.gltf`) para garantir que o projeto funcione imediatamente.

> Para cumprir o requisito de origem Sketchfab, substitua `models/sample-model.gltf` por um modelo baixado do Sketchfab com licença compatível (CC Attribution ou similar). Salve o arquivo como `models/sample-model.gltf` e atualize o `README` com o link de origem.
