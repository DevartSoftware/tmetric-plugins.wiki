This article explains how you can add a new timer integration with a web app that is not yet supported by TMetric.

The primary way to add an integration is to contribute to this repository. Just follow the instructions below.

But what if you have your custom private web app? We won't add it to our repository and using the extension in a development mode is a lame option.

We provide a way to support your private system. If that's your case refer to [How to: Integrate TMetric with Private Web App](https://github.com/DevartSoftware/tmetric-plugins/wiki/How-to:-Integrate-TMetric-with-Private-Web-App) article.

## Objective
Add the **Start Timer** button to an issue page of the **virtual Web app** called
**BigIssueTrac**.

The following picture is an example of how the Start Timer button looks in **Trello**.

![Trello](https://tmetric.com/media/1433/tmetric-extension-trello.png)

## Preparing for development

1. Fork the [tmetric-plugins](https://github.com/DevartSoftware/tmetric-plugins)
repo. See [Fork A Repo](https://help.github.com/articles/fork-a-repo/) article
if you've never done this before.
2. Install [Node.js](https://nodejs.org)
3. Open the project's folder and build the project by running the following script.
```sh
$ npm install
$ npm -g install gulp-cli
$ npm -g install typescript@1.8.x
$ gulp build
```
If you are building on Windows you can simply run `install.bat` and then `build.bat`.

## Writing code

TMetric browser extension as well as sample code is written in
[TypeScript](https://www.typescriptlang.org/).

### 1. Create an empty integration
The code inserting the timer button into a Web page runs as
[content script](https://developer.chrome.com/extensions/content_scripts).

Create `bigIssueTrac.ts` file in `src\in-page-scripts\integrations\` folder
with a following content.

```javascript
class BigIssueTrac implements WebToolIntegration {
  /**
   * The array of URLs (with wildcards) that are used to identify
   * pages as those that belong to the service.
   */
  matchUrl = [
  ];

  /**
   * If the service may be on a custom domain implement this method
   * to identify pages of the service by other features (e.g. meta-tags).
   */
  match = {
    return false;
  }

  /**
   * observeMutations = true means that the extension observes the page for
   * dynamic data loading. This means that, if the tool loads some parts of
   * the page with AJAX or generates dynamically, the TMetric extension waits
   * until all loading is done and then adds the button to the page.
   */
  observeMutations = true;

  /**
   * Extracts information about the issue (ticket or task) from a Web
   * page by querying the DOM model.
   */
  getIssue(issueElement: HTMLElement, source: Source): WebToolIssue {
    return null;  
  }

  /**
   * Inserts the timer button for the identified issue into a Web page.
   */
  render(issueElement: HTMLElement, linkElement: HTMLElement) {
  }
}

IntegrationService.register(new BigIssueTrac());
```

### 2. Include the integration file to the project
1. Add `bigIssueTrac.ts` to the `files` section on the `src\tsconfig.json`
file to compile it.
```json
{
    "files": [
        "in-page-scripts/integrations/bigIssueTrac.ts",
    ]
}
```
*The sample is not the full tsconfig.json.*

2. Add `bigIssueTrac.js` to the `content_scripts -> js` section on the
`src\manifest.json` to include the script into the extension.
```json
{
    "content_scripts": [
        {
            "js": [
                "in-page-scripts/integrations/bigIssueTrac.js",
            ]
        }
    ]
}
```
*The sample is not the full manifest.json.*

### 3. Implement integration's methods
When you implement the `WebToolIntegration` interface the final version of
`bigIssueTrac.ts` may look like the following code.

```javascript
class BigIssueTrac implements WebToolIntegration {
  /**
   * The array of URLs (with wildcards) that are used to identify
   * pages as those that belong to the service.
   */
  matchUrl = [
    '*://*.bigissuetrac.com/issues/*'
  ];

  /**
   * If the service may be on a custom domain implement this method
   * to identify pages of the service by other features (e.g. meta-tags).
   */
  match = {
    return $$.getAttribute('meta[name=application-name]', 'content') == 'BigIssueTrac';
  }

  /**
   * observeMutations = true means that the extension observes the page for
   * dynamic data loading. This means that, if the tool loads some parts of
   * the page with AJAX or generates dynamically, the TMetric extension waits
   * until all loading is done and then adds the button to the page.
   */
  observeMutations = true;


  /**
   * Extracts information about the issue (ticket or task) from a Web
   * page by querying the DOM model.
   */
  getIssue(issueElement: HTMLElement, source: Source): WebToolIssue {
    var issueId = $$.try('.ticket-id').textContent;
    var issueName = $$.try('.ticket-name').textContent;
    var serviceUrl = source.protocol + source.host;
    var issueUrl = source.path;
    var projectName = $$.try('.project-name').textContent;
    var tagNames = $$.all('.labels').map(label => label.textContent);

    return { 
      issueId,
      issueName,
      issueUrl,
      projectName,
      serviceUrl,
      serviceType: 'BigIssueTrac',
      tagNames
    };
  }

  /**
   * Inserts the timer button for the identified issue into a Web page.
   */
  render(issueElement: HTMLElement, linkElement: HTMLElement) {
    var host = $$('.link-list');
    if (host) {
      var container = $$.create('li');
      container.appendChild(linkElement);
      host.appendChild(container);
    }
  }
}

IntegrationService.register(new BigIssueTrac());
```

## Submitting code to the main repo
1. After you test the new integration and make sure it's working properly, list
the supported system in the *Supported services* section on the `README.md` file.
2. Please use `git squash` and merge all your commits into one. This helps
keeping the Git log more compact and clear.
3. Open a [Pull Request](https://help.github.com/articles/creating-a-pull-request/)
