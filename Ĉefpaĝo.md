# Kiel disvolvi la retejon de IJS 2017?

## Rapida komenco

`python3 -m pip install --user lektor`

`git clone git@github.com:miesz/ijs2017.git`

`cd ijs2017`

`lektor server`

```bash
 * Project path: ~/ijs2017/IJS 2017.lektorproject
 * Output path: ~/.cache/lektor/builds/ecb793a7be5735506aa0f21e26cbbb6a
 * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
Started source info update
Finished source info update in 2.05 sec
Started build
Finished build in 0.10 sec
```

Nun eblas kontroli en la krozilo ke la retejo bone funkcias: 

Notinda ke la nuna versio de la retejo estas en `/home/$USER/.cache/lektor/builds/ecb793a7be5735506aa0f21e26cbbb6a` kaj de tiu dosierujo eblas transmeti per [simpla FTP](ftp).

Alternativa ebleco: `lektor build --output-path build` kaj nun estas en la dosierujo `build` (aŭ kiel vi volas nomi ĝin).

## Pri [Lektor](https://www.getlektor.com/docs/)

Lektor estas statika CMS, kiu enhavas administrilon, alireblas klakante sur la krajono (aŭ `/admin`).

### Modeloj

Por havi administrilon, la projekto havas plurajn paĝojn kiuj posedas [modelojn](https://www.getlektor.com/docs/models/), en la `models/*.ini` dosieroj.

Estas baza ŝablono (`templates/layout.html`) kaj unu ŝablono per modelo (`templates/page_name.html`).

### [Tradukoj](https://www.getlektor.com/docs/content/alts/)

- [**Alternitiva enhavo**](https://www.getlektor.com/docs/content/alts/): La paĝoj en Esperanto (`content/page_name.lr`) estas tradukitaj en la proksima dosiero `content/page_name+hu.lr`
- **Reuzeblaj eroj**: Simile al `gettext`, la teksto de la butonoj, ktp… estas tradukituj en [DataBags](https://www.getlektor.com/docs/content/databags/).

## Stilo

La CSSaro uzata estas [Material Design lite](https://getmdl.io/components/index.html).

La aldonita CSS troviĝas en [`assets/static/style.css`](../tree/master/assets/static)
