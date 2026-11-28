# VERGANI PEDALBOARD

Pedalboard virtual de guitarra que roda no navegador: **afinador → overdrive →
distorção → detune → chorus → delay**, com oito presets, tudo em true bypass.

**https://thiagodix.github.io/pedalboard/**

- **True bypass:** pedal desligado não está no caminho do som; a entrada vai direto
  para a saída (o teste compara com uma cadeia sem pedais e a diferença é zero).
- **Afinador:** ligado, deixa a saída muda e mostra nota, Hz e cents. Tecla `T`.
- **Detune:** de -50 a +50 cents (`gt-processor.js`).
- **Latência:** o app pede ao navegador o menor atraso possível, não usa compressor nem oversampling na saída (a cadeia com tudo desligado atrasa 0 amostras) e mostra o atraso estimado no topo (⏱).
- Footswitch, arrastar o knob, toque duplo para o valor original, teclas `1` a `8`.
  Use fone de ouvido.

## Publicar (GitHub Pages)

Uma única vez: **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`**.
Depois disso, cada push em `main` atualiza o site.

## Testes

```bash
node tests/dsp-test.js          # detune, curvas de saturação, presets
python3 -I tests/ui-test.py .   # Chromium de verdade (Playwright)
```

Copyright (c) 2026 Thiago Galvão. Todos os direitos reservados (ver `LICENSE`).
Fontes Roboto e Russo One sob a SIL Open Font License (`assets/OFL-*.txt`).
