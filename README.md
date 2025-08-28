# Extrator de Tabelas BOM

Ferramenta em Python para extração automatizada de tabelas BOM (Bill of Materials) a partir de imagens. Utiliza OCR com Tesseract e processamento de estrutura tabular com OpenCV para gerar arquivos CSV com os dados extraídos.

## Funcionalidades

- Extração de texto de imagens contendo tabelas BOM
- Reconhecimento de estrutura tabular com OpenCV
- Geração de arquivos `.csv` com os dados organizados
- Suporte a imagens escaneadas e capturas de tela

## Requisitos

- Python 3.8+
- Tesseract OCR instalado no sistema
- Bibliotecas Python:
  ```bash
  pip install pytesseract opencv-python pandas pillow
  ```
