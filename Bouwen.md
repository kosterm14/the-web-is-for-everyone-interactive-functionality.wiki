* [Get](https://github.com/kosterm14/the-web-is-for-everyone-interactive-functionality/wiki/Bouwen#get)
* [Post](https://github.com/kosterm14/the-web-is-for-everyone-interactive-functionality/wiki/Bouwen#post)
* [Data](https://github.com/kosterm14/the-web-is-for-everyone-interactive-functionality/wiki/Bouwen#data)
* [Mobiel](https://github.com/kosterm14/the-web-is-for-everyone-interactive-functionality/wiki/Bouwen#mobiel)

## Get
``` node
server.get('/method/:slug/form', (request, response) => {
    const url = "https://api.visualthinking.fdnd.nl/api/v1/comments?id=clbm2lst10kxy0aw1lnu15898&first=1000"
    const url2 = "https://api.visualthinking.fdnd.nl/api/v1/"

    let detailPageUrl = url2 + "method/" + request.params.slug;

    // fetchJson(url).then((data) => {
    //     response.render('form', data)
    // })

    fetchJson(detailPageUrl).then((data) => {
        response.render('form', data)
    })
})
```
Ik geef de api aan met de url en zet die url dan om in data (een json file) die ik render op de formulier pagina. Ik probeerde twee verschillende API's mee te geven maar dit lukt me jammer genoeg niet.

### UPDATE

``` node
server.get('/method/:slug/form', (request, response) => {

    const baseurl = "https://api.visualthinking.fdnd.nl/api/v1/"
    const commentUrl = `${baseurl}comments` + "?id=" + request.query.id

    let detailPageUrl = baseurl + "method/" + request.params.slug;

    fetchJson(detailPageUrl).then((data) => {
        fetchJson(commentUrl).then((data2) => {
            const newdata = { detail: data, form: data2, slug: request.params.slug }
            response.render('form', newdata)
        })
    })
})
```
Het is me inmiddels met de hulp van Suus wel gelukt om data uit twee verschillende API's mee te geven. Ik doe dit door een variabele aan te maken die newdata heet en deze de data van beide url's mee te geven, plus de slug. Het slug gedeelte is een extraatje, het is niet noodzakelijk.

## Post
``` node
server.post('/method/:slug/form', (request, response) => {

    const baseurl = "https://api.visualthinking.fdnd.nl/api/v1/"
    const url = `${baseurl}comments`

    postJson(url, request.body).then((data) => {
        let newComment = { ...request.body }

        if (data.success) {
            response.redirect("/method/" + request.params.slug + "/form?id=" + request.body.methodId)
        } else {
            const errormessage = `${data.message}: Werkt niet:(`
            const newdata = { error: errormessage, values: newComment }

            response.render('form', newdata)
        }
    })
})
```
Ik gebruik een combinatie van baseurl en 'comments' om zo de url https://api.visualthinking.fdnd.nl/api/v1/comments te maken. De "/method/:slug/form" geeft aan dat je de comment op de pagina van de huidige method plaatst. Het stukje code bij de if (data.success) is een redirect naar de huidige pagina waardoor je pagina refreshed en je de geplaatste comment meteen ziet.

``` html
<input type="hidden" name="methodId" id="methodId" placeholder="..."
                            value="<%= detail.method.id %>" />
```
In de html geef ik ook een value mee aan de methodId om zo de volledige url https://api.visualthinking.fdnd.nl/api/v1/comments?id="de id van de huidige method" te krijgen. Dit is het linkadres waar ik naar post.

## Data
De api geeft aan welke informatie je mee moet geven om te posten.

![image](https://user-images.githubusercontent.com/61830362/227910167-b5be2a3b-9a3b-43ff-9234-d8f3b48403ce.png)

Dit zijn:
* author
* text
* methodId

``` html
<form action="/method/<%= detail.method.slug %>/form" method="post">
            <% if(locals.error !==undefined){ %>
                <p class="message">
                    <%= error %>
                </p>
                <% } %>

                    <fieldset>
                        <legend><span></span>Comments hier pls:)</legend>

                        <label for="author">Naam</label>
                        <input required type="text" name="author" id="author" placeholder="..." />

                        <label for="text">Jouw comment</label>
                        <input required type="text" name="text" id="text" placeholder="..." />

                        <label for="methodId"></label>
                        <input type="hidden" name="methodId" id="methodId" value="<%= detail.method.id %>" />

                        <input class="submit-button" type="submit" value="Verzend" />
                    </fieldset>
        </form>
```
In dit formulier geeft de gebruiker mij de author en text die ik nodig heb. De methodId is dynamisch, dit is namelijk de methodId van de huidige werkvorm. Dit input veld heb ik hidden gemaakt omdat de gebruiker dit zelf niet mee hoeft te geven.

## Mobiel
Ik heb deze media query gebruikt om een mobiele versie te maken van mijn webpagina's. De onderstaande code zal alleen gebruikt worden als het formaat van het apparaat een width heeft van maximaal 38.4 rem. Een mobiel formaat dus.

```css
/* Mobile */
@media only screen and (max-width: 38.4rem) {

    /* index */
    .searchbar {
        padding-left: 1.4rem !important;
    }

    .methods {
        padding-left: 0rem !important;
    }

    .method {
        width: 100% !important;
    }

    /* header */
    .logo {
        padding-left: 1rem;
    }

    .navheader {
        padding-right: 0rem;
    }

    h1 {
        padding-left: 1rem;
    }

    .line {
        padding-left: 1.5rem;
    }

    .arrows {
        width: 3%;
    }

    .navmain {
        flex-wrap: wrap;
    }

    .navmain ul {
        flex-wrap: wrap;
        padding-right: 0rem;
        padding-left: 0.5rem;
    }

    /* template */
    .template-url {
        width: calc(39.8rem/2);
        height: calc(27rem/2);
        margin-top: 4rem;
    }

    /* beschrijving */

    .tags-b {
        margin-left: 1rem;
        align-items: center;
        flex-wrap: wrap;
    }

    .icon {
        width: 8%;
        height: 8%;

        margin-bottom: 0.8rem;
    }

    .text {
        margin-left: 0rem;
        margin-bottom: 3rem;
        max-width: 17rem;
        font-size: 1rem;
    }

    /* stappenplan */

    .columntag {
        margin-left: 0rem;
        flex-wrap: wrap;
    }

    .tags-s {
        margin-top: 1rem;
    }

    .tag {
        margin-right: 0.8rem;
    }

    .full-s {
        flex-direction: column;
        margin-left: 0rem;
    }

    .description {
        margin-left: 0rem;
    }

    .description p {
        margin-left: 1rem;
        max-width: 17rem;
    }

    .description ul {
        margin-left: 2rem;
        max-width: 17rem;
    }

    .steps {
        width: 75%;
        margin-top: 1rem;
    }

    /* voorbeelden */

    .carousel {
        margin-top: 4rem;
    }

    .carousel-container {
        height: 50%;
    }

    .carousel-button-left,
    .carousel-button-right {
        top: 25%;
    }

    /* feedback */
    .form {
        flex-wrap: wrap;
        flex-direction: column-reverse;
    }

    form {
        width: 100%;
    }

    .hexUp,
    .hexDown {
        width: calc(300px/8);
        height: calc(275px/8);
        clip-path: polygon(25% 0%, 75% 0%, 100% 50%, 75% 100%, 25% 100%, 0% 50%);
        background: var(--yellow);
    }
}
```