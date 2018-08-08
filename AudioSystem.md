The audio system is our abstraction layer from the system audio.

Every audio input and audio output should go through it.
Manually using java DataLines or Clips will break the Docker Container.

The main interface is AudioManager.