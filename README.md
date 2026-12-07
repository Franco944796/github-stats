# GitHub Stats · estilo terminal Kali

<div align="center">
<img src="https://github.com/Franco944796/github-stats/blob/generated/overview.svg?raw=true" alt="Estadísticas de GitHub" width="49%" />
<img src="https://github.com/Franco944796/github-stats/blob/generated/languages.svg?raw=true" alt="Lenguaje principal" width="49%" />
</div>

Genera las imágenes de estadísticas de mi [perfil de GitHub](https://github.com/Franco944796)
con GitHub Actions. Es una versión modificada de
[jstrieb/github-stats](https://github.com/jstrieb/github-stats).


## Qué cambia respecto del original

- **Estilo terminal de Kali Linux:** prompt `┌──(franco㉿kali)-[~]`, ventana de
  Xfce y animación de tipeo. Si el navegador pide menos movimiento, las
  imágenes se muestran sin animar.
- **Sin estrellas ni forks:** contribuir a proyectos grandes o tener forks de
  ellos inflaba esos números con datos ajenos.
- **Solo el lenguaje principal**, con su porcentaje y una barra.
- **Opción `EXCLUDE_FORKS`:** no cuenta los lenguajes, estrellas ni forks de los
  repos que son forks. Las contribuciones y las líneas cambiadas sí se cuentan,
  porque son commits propios.
- **Más tolerante a errores de GitHub:** si la API de estadísticas responde con
  un error 5xx (por ejemplo, `504 Gateway Timeout` en repos grandes), el
  programa clona el repo y cuenta las líneas con `git` en lugar de fallar.


## Qué muestra

| Imagen | Datos |
|---|---|
| `overview.svg` | Contribuciones, commits, pull requests, líneas cambiadas y repos con aportes |
| `languages.svg` | El lenguaje más usado, por tamaño de código en repos propios sin forks |


## Cómo funciona

El workflow [`main.yml`](.github/workflows/main.yml) compila el programa (Zig
0.16), consulta la API de GitHub y sube las imágenes a la rama
[`generated`](../../tree/generated). Se ejecuta:

- todos los días a las 00:05 UTC,
- con cada push a `master`,
- a mano, desde [Actions](../../actions) → "Generate Stats Images" → "Run workflow".


## Configuración

Secretos del repositorio (Settings → Secrets and variables → Actions):

| Secreto | Uso |
|---|---|
| `ACCESS_TOKEN` | **Obligatorio.** Token *classic* con permisos `read:user`, `user:email` y `repo`. |
| `EXCLUDE_REPOS` | Repos a excluir, separados por comas. Acepta comodines, como `usuario/*`. |
| `EXCLUDE_LANGS` | Lenguajes a excluir, separados por comas. |

Opciones definidas en el workflow:

| Variable | Valor | Efecto |
|---|---|---|
| `OWN_REPOS_ONLY` | `true` | Cuenta lenguajes, estrellas y forks solo en repos propios. |
| `EXCLUDE_FORKS` | `true` | Además, deja afuera los forks. |
| `EXCLUDE_PRIVATE` | `false` | Incluye los repos privados. |
| `MAX_RETRIES` | `5` | Reintentos ante límites de la API antes de clonar el repo. |

El diseño está en [`src/templates/`](src/templates). Cada plantilla es un SVG con
campos entre llaves dobles que el programa reemplaza:

- `overview.svg`: `contributions`, `commits`, `prs`, `lines_changed`, `repos`
- `languages.svg`: `top_lang`, `top_color`, `top_percent`

`overview.svg` también puede usar `name`, `own_repos` y `external_repos`, y
`languages.svg` puede usar `lang_list` y `progress` para mostrar todos los
lenguajes.


## Uso en el README del perfil

```html
<img src="https://github.com/Franco944796/github-stats/blob/generated/overview.svg?raw=true" alt="Estadísticas de GitHub" width="49%"/>
<img src="https://github.com/Franco944796/github-stats/blob/generated/languages.svg?raw=true" alt="Lenguaje principal" width="49%"/>
```


## Probar en local

```bash
zig build
./zig-out/bin/github-stats --access-token TU_TOKEN --json-output-file stats.json
# Regenerar las imágenes desde el JSON, sin volver a consultar la API:
EXCLUDE_FORKS=true OWN_REPOS_ONLY=true ./zig-out/bin/github-stats --json-input-file stats.json
```


## Limitaciones

- Las líneas cambiadas pueden diferir de lo que muestra GitHub: los commits
  hechos con correos que ya no están vinculados a la cuenta no se cuentan.
- Solo aparecen los repos donde hay commits; abrir un issue no alcanza.
- La API de GitHub a veces falla por un rato. Si una ejecución falla, la
  siguiente suele funcionar sin cambios.


## Créditos y licencia

Basado en [jstrieb/github-stats](https://github.com/jstrieb/github-stats) de
Jacob Strieb. Se distribuye bajo la licencia [GPL-3.0](LICENSE), igual que el
original.
