# curso GIT_SQL - Nivel basico ( en local)

## Índice -
1. [introduccon  a GIT](#1.introduccion-a-git)


## 1.introduccion-a-git
### Qué es Git ?
Git es un **sistema de control de versiones** distribuido que permite:
- guardar le historial completo de cambios de tu proyecto 
- Trabajar en varias versiones del codigo simultaneament
- colaborar con otrsos desarroladores
- volver a versiones anteriores si algo falla

### Conceptos clave
- **Repositorios ( REPO )**  : carpeta que contiene tu proyecto y todo su historial.
- **Commit** : instantanea / snap del projecte en un moment donat. 
- **Branch** : linia de desarrollo independiente . 
- **WorkingDirectory** : Carpeta de treball actual.
- **Push** : Subir a repositorio remoto los cambios.(del commit)
- **Pull** : Bajar a repsositorio local los cambios del projecte remot.
- **Pull Request (PR)** : Sol·licitud de revisió de codi  per aprovació i poder fusionar amb la branca principal.
- **Merge** : Fusionar una branca amb una altra. 
- **prova de canvis** per si de cas


## 2. Configuracion Inicial
abans de començar s'ha de conectar amb github per poder incloure la info dels commits per saber qui els fa ( tu ) 

###  Configurar usuari i mail 
```bash
git config --global user.name "elmeuusuaridegithub" 
git config --global user.email "elmeu@mail.com
```
