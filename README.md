# DigitaHinos Trompete

Visualizador MIDI com trompete animado (Si♭ ou Dó) (3 pistões, tabela de digitação completa de Fá♯3 a Fá6 escrito, com as digitações alternativas em pistões pequenos): os pistões descem e a tubulação extra de cada um acende, com o harmônico, a pauta em clave de Sol e o compositor.

- Seletor Si♭ / Dó no canto do instrumento: em Si♭ a nota na pauta é a ESCRITA (um tom acima do som real); em Dó, escrita = som. O MIDI e o áudio usam sempre o som real.
- Compositor com exportação WAV, MIDI, JSON e partitura em PDF (clave de Sol, com o desenho dos pistões sob cada nota); projetos salvos no navegador, autosave e importação de MIDI.
- Publicação: suba os arquivos no GitHub Pages. A cada versão nova, mude `CACHE_NAME` em `sw.js`.
- Pistões: 1 = −2 semitons, 2 = −1, 3 = −3. Alcance (som real): Mi3 a Mi♭6 (notas fora dele são dobradas de oitava).

## Partitura ao vivo e repetições
A partitura que acompanha a música mostra o desenho dos pistões sob as notas. A ordem de execução respeita repetições e casas 1.2./3., inclusive a última nota antes do coro (ex.: hino 61).

## Modo leve e offline
- **Modo leve ⚡**: liga sozinho em celular fraco (memória ≤ 2 GB ou ≤ 4 núcleos), pelo botão ⚡ no topo ou com `?lite=1` no endereço (`?lite=0` desliga naquela visita). Desliga animações/sombras/backdrop-filter, limita a resolução do desenho (DPR ≤ 1,5), tira o reverb e anima a ~30 quadros/s.
- **Áudios offline**: o botão "⬇ Baixar áudios para usar offline" (topo e tela inicial) pré-baixa os 11 áudios do trompete (~1,5 MB) para o Cache Storage, com progresso; eles ficam num cache separado, preservado quando o app atualiza. Cada hino aberto também fica guardado para tocar offline depois.
- **Partitura**: no modo grátis, só o primeiro sistema da partitura do hino fica nítido; o restante fica desfocado com cadeado (🔒) e abre o aviso do Pro — igual ao Violino. Quem pagou o Pro vê a partitura inteira.
