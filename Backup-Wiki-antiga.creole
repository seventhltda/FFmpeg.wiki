= FFMpeg =

= Novo build - agora no Jenkins = 
  * [wiki:Jenkins/FFMpeg]
  * As DLLs são automaticamente colocadas na pasta \\servarq\Seventh\Desenvolvimento\Dependencias-DLLs\FFMpegBuild após o build pelo Jenkins

= Histórico de compilações anteriores =
  * [wiki:HistoricoCompilacoesFfmpeg]

= Compilando uma nova versão do FFMpeg: =

'''MingW''' - linha de comando Linux (para Windows!) + compilador GCC
- Copiar do diretório "\\servarq\Seventh\Desenvolvimento\FFMpeg\MingW" para o o seu diretório "D:\MingW";
- Precisa ser em D:\MingW para funcionar;

'''Fontes do Ffmpeg'''
  * Nossa copia está em https://servarq:8443/svn/ffMpeg/branches/ffmpeg-2.3.5/

'''Compilando'''
- Iniciar a linha de comando: \MinGW\msys\1.0\msys.bat
- Dentro do console, entre na pasta do ffmpeg e em seguida:
  - make distclean
  - make clean
  - Opção para DLL completa
    - ./configure --enable-shared --disable-static --enable-memalign-hack --disable-debug --disable-devices --enable-gpl --enable-libmp3lame
  - Opção para DLL otimizada, apenas as funcionalidades usadas nos produtos Seventh
    - ./configure --disable-static --disable-debug --disable-network --disable-filters --disable-indevs --disable-bsfs --disable-ffserver --disable-ffplay --disable-decoders --disable-demuxers --disable-encoders --disable-muxers --disable-protocols --enable-decoder=h264 --enable-decoder=mjpeg --enable-decoder=mpeg1video --enable-decoder=mpeg2video --enable-decoder=mpeg4 --enable-decoder=mpegvideo --enable-decoder=pcm_mulaw --enable-decoder=pcm_alaw --enable-decoder=adpcm_ct --enable-decoder=adpcm_ima_apc --enable-decoder=adpcm_g726 --enable-decoder=aac --enable-demuxer=h264 --enable-demuxer=m4v --enable-demuxer=mjpeg --enable-demuxer=mpegps --enable-demuxer=mpegts --enable-demuxer=mpegtsraw --enable-demuxer=mpegvideo --enable-demuxer=pcm_mulaw --enable-demuxer=pcm_alaw --enable-demuxer=aac --enable-encoder=pcm_mulaw --enable-encoder=pcm_alaw --enable-encoder=adpcm_g726 --enable-encoder=aac --enable-shared --enable-memalign-hack --enable-cross-compile --enable-gpl --enable-nonfree --arch=x86 --target-os=mingw32
  - make
[[BR]]

As dlls geradas pelo FFMPEG que são realmente utilizadas no sistema são: [[BR]]
- avcodec-55.dll[[BR]]
- avformat-55.dll[[BR]]
- avutil-52.dll[[BR]]
- swscale-2.dll [[BR]]
- Existe mais uma DLL que não é gerada pela build, mas é uma dependência dessas DLLs: libiconv-2.dll (está commitada no SVN DGuardCenter\Bin)

== Mais instrucoes ==
  * https://trac.ffmpeg.org/wiki/CompilationGuide

== Midias ==
  * Exemplos de midias: http://samples.mplayerhq.hu/
