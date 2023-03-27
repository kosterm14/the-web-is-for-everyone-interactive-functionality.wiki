* [Get](https://github.com/kosterm14/the-web-is-for-everyone-interactive-functionality/wiki/Bouwen#get)
* [Post](https://github.com/kosterm14/the-web-is-for-everyone-interactive-functionality/wiki/Bouwen#post)
* [Data](https://github.com/kosterm14/the-web-is-for-everyone-interactive-functionality/wiki/Bouwen#data)

## Get
``` node
server.get('/form', (request, response) => {
    const url = "https://api.visualthinking.fdnd.nl/api/v1/comments?id=clbm2lst10kxy0aw1lnu15898&first=1000"

    fetchJson(url).then((data) => {
        response.render('form', data)
    })
})
```
Ik geef de api aan met de url en zet die url dan om in data (een json file) die ik render op de formulier pagina.

## Post
``` node
server.post('/form', (request, response) => {

    const baseurl = "https://api.visualthinking.fdnd.nl/api/v1/"
    const url = `${baseurl}comments`

    postJson(url, request.body).then((data) => {
        let newComment = { ...request.body }

        if (data.success) {
            response.redirect('/?memberPosted=true')
            // TODO: squad meegeven, message meegeven
            // TODO: Toast meegeven aan de homepagina
        } else {
            // response.redirect('/new/?memberPosted=false')
            const errormessage = `${data.message}: Werkt niet:(`
            const newdata = { error: errormessage, values: newComment }

            response.render('form', newdata)
        }
    })
})
```
Ik gebruik een combinatie van baseurl en 'comments' om zo de url https://api.visualthinking.fdnd.nl/api/v1/comments te maken. 

``` html
<input type="hidden" name="methodId" id="methodId" placeholder="..."
                            value="clbm2lst10kxy0aw1lnu15898" />
```
In de html geef ik ook een value mee aan de methodId (clbm2lst10kxy0aw1lnu15898om) zo de volledige url https://api.visualthinking.fdnd.nl/api/v1/comments?id=clbm2lst10kxy0aw1lnu15898 te krijgen. Dit is het linkadres waar ik naar post.

## Data
De api geeft aan welke informatie je mee moet geven om te posten.

![image](https://user-images.githubusercontent.com/61830362/227910167-b5be2a3b-9a3b-43ff-9234-d8f3b48403ce.png)

Dit zijn:
* author
* text
* methodId

``` html
<form action="/form" method="post">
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
                        <input type="hidden" name="methodId" id="methodId" placeholder="..."
                            value="clbm2lst10kxy0aw1lnu15898" />

                        <input class="submit-button" type="submit" value="Verzend" />
                    </fieldset>
        </form>
```
In dit formulier geeft de gebruiker mij de author en text die ik nodig heb. De methodId is altijd hetzelfde, dit is namelijk de methodId van de huidige werkvorm.