# MKVNix

Port nativo do **MKVToolNix** para Android — remux de verdade direto no celular, sem emulador.

O MKVNix usa o motor oficial do MKVToolNix (versão 104.0) compilado para ARM64, com uma interface feita para o celular: preta AMOLED, em português e pensada para quem faz remux no aparelho.

## Recursos

- **Multiplexação completa**: vídeo, áudio, legendas e anexos, com opções avançadas por faixa (atraso, esticamento, FPS, proporção, recorte, codificação, compressão), divisão da saída e reordenação de faixas.
- **Grava onde você quer**: memória interna, cartão SD e pendrive, direto no destino, sem copiar o filme para pastas temporárias.
- **Ferramentas**: informações do arquivo, editor de cabeçalhos, editor de capítulos (visual e texto), extração de faixas e anexos.
- **Fila e histórico persistentes**: feche o app e retome de onde parou; repita um trabalho anterior em um toque.
- **Presets de multiplexação**: salve o seu jeito de montar (faixas, idiomas, padrão/forçada) e aplique em um toque nos próximos arquivos.
- **Remux no lugar (experimental)**: remova faixas reescrevendo o próprio arquivo, sem precisar de espaço para duplicar um filme gigante. Com pré-varredura de segurança antes de tocar no arquivo.
- **Confiabilidade**: saída protegida (só vai ao destino se der certo), verificação do arquivo gerado, pré-checagem de espaço e motivos de falha em português claro.
- **Avisos e sons próprios**, tema com cor trocável, modo horizontal estilo PC ativado por botão e atualização pelo próprio app a partir da beta 5.18.

## Como instalar

1. Baixe o arquivo `.apk` mais recente na página de [Releases](../../releases).
2. Abra o arquivo e permita a instalação quando o Android pedir.
3. Na primeira abertura, libere o acesso aos arquivos para o app ler e gravar no lugar, inclusive no SD e no pendrive.

Requisitos: Android 9 ou mais novo, aparelho ARM64 (praticamente todos os celulares atuais).

## Como atualizar

A partir da beta 5.18, o próprio app avisa quando há versão nova, mostra o que chegou de novo e atualiza em um toque, instalando por cima e mantendo seus dados, tema, fila e histórico. Você também pode baixar a versão nova manualmente nas Releases e instalar por cima, sem desinstalar nada.

## Créditos e licença

O motor é o [MKVToolNix](https://mkvtoolnix.download/), de Moritz Bunkus, software livre sob a licença GNU GPL v2. O código-fonte correspondente acompanha cada Release.

O MKVNix é um projeto **não oficial**, feito por fã para uso pessoal, sem afiliação com o autor do MKVToolNix. Matroska e MKVToolNix são marcas de seus respectivos donos.
