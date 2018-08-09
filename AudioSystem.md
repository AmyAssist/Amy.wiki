The audio system is our abstraction layer from the system audio.

Every audio input and audio output should go through it.
Manually using java DataLines or Clips will break the Docker Container.

The main interface is AudioManager.

It is very important, that any AudioInputStream obtained by AudioManager.getInputStreamOfAudioEnvironment() is read with appropriate speed and is closed when not needed anymore.