# MillcoUtils

Very opinionated ProcessWire module that does useful things that I like to have across most sites. 

It is very much tied into the way we build sites so might not be super useful for you, but we use it on pretty much all the sites we build.

I was spurred into action to put these things into a module by Bernhard's [RockFrontend](https://processwire.com/modules/rock-frontend/) module. That's a lot fancier than this is ever likely to be so go and check that out.

stephen.

# Things it does so far.

## Edit bar

Adds an edit link and link to the page tree to front end pages for logged in users. Superusers also get a link to edit the template. This behaves in a simlar fashion to Bernhard's RockFrontend edit bar. You can set the inital position of the toolbar in admin now (it can be dragged when editing a page as well.)

You can also add buttons by adding a link, label and icon to the relevant config field. 

![Screenshot of a couple of example edit bar layouts](edit_bar_examples.png)

At the moment I've got a limited number of icons included but you can add more or I probably will when I'm adding them. The ones I'm using at the mo are the IBM Carbon icons [grabbed from here](https://icon-sets.iconify.design/carbon/)   

## Nonce

Adds a nonce property to your page which you can add to your [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) (CSP) and then inline script / styles.

    // Add your CSP metatag with the script nonce value set to $mu->nonce  

	<meta http-equiv="Content-Security-Policy" content=" default-src  'self' https://cdn.usefathom.com/ https://www.youtube.com https://www.youtube-nocookie.com ; font-src 'self' ; style-src 'self' 'unsafe-inline'; script-src 'self' https://cdn.usefathom.com/ 'nonce-<?=$mu->nonce?>'; img-src * data: ;">

	// This means that only scripts with the same nonce property will be allowed to run. 
	// Any inline scripts that get added to your site via nasty comment markup or whatever will be prevented from running.  

	<script nonce="<?=$mu->nonce;?>">
		alert("Successful boop!");
	</script>

The nonce this module creates is available both as:

	$page->nonce

and

	$mu->nonce

I really recommend using a CSP if you don't already.

## Inline icons

	$mu->file_icon('whatever');

will inline an svg file with the name whatever.svg if it exists in the site/assets/images/ or a folder relative to that if you've configured it. NB this used to default to images/icons so if you update you might need to specify the 'icons' folder now.

If you want to use the icons included in this module then you can use:

	$mu->icon('whatever');

Most of these are IBM Carbon icons which use an Apache 2.0 license.
 
We normally use 'currentColor' in SVGs loading this way.

	// A link with an inlined SVG icon with the fill set to currentColor will
	// pick up the text colour you've set for links and hover states in CSS  

	<a href="/">Link with icon <?=$mu->file_icon('heart')?></a>

## Styles

	$mu->styles();

Outputs a `<link rel="stylesheet">` tag for every `.css` file in the top level of `site/templates/css/`, plus a template specific stylesheet if there is one and anything in `site/templates/css/components`. That's usually all I need in the `<head>` of a site:

	echo $mu->styles();

Files are listed in alphabetical order, so the numeric prefixes we normally use (`00_definitions.css`, `02_variables.css`, `10_millco_base.css`, `20_layout.css` …) control the cascade. Only the top level of the directory is scanned along with the `template_styles` and `components` directory so if you want any other subfolders included you will need to add them explicitly.

The first argument is the directory to scan, relative to `site/templates/`, so if you keep your CSS somewhere else (say you want a print stylesheet for example) just pass it:

	echo $mu->styles('css/print');

Paths are always resolved from `site/templates/`, never from the current working directory, so pass a path relative to `site/templates/`. A leading or trailing slash is stripped, an empty value or one containing `..` returns an empty string, and a directory that does not exist just outputs nothing.

### Template specific styles

By default we also look for a stylesheet named after the current page's template in a `template_styles` subfolder of the styles directory:

	site/templates/css/template_styles/home.css
	site/templates/css/template_styles/become_a_member.css

If that file exists it's added **after** the shared files, so it can override them. If you don't want that behaviour then turn it off with the `template_specific` option:

	echo $mu->styles('css', ['template_specific' => false]);

### Cache busting

Each link gets a `?v=` value so browsers pick up changes:

- with `$config->debug` on, the current timestamp;
- otherwise the asset version from the `CacheControlTools` module if it's installed;
- otherwise `1`.

If you're using ProCache then this isn't really needed, but it doesn't do any harm.

## Source set and defaults for image markup

	$mu->source_set($image);

Source set is pushing it a bit, but if you pass an image to $mu->source_set() then we'll wrap it in a picture element with webp and original versions of the image. 

We also create a smaller version of the image for mobile devices.

The function takes an image, optional width and height and then an array of various options:

	echo $mu->source_set($page->featured_image, 640, 480, ["class" => " card_image", "no_caption" => 1,  "not_lazy" =>1, "quality" => "high", "upscale" => 1 ]);

The function checks for a custom image field 'image_caption' and will wrap the picture element in figure tags with a caption.

Alt text is pulled from either an 'image_alt' field or the img 'description' value.

## Millco Utils Textformatter

The module now also installs a TextFormatter. If you add this to a text field then it replaces inline images with a source set and tidies up some tags that TinyMCE puts in but shouldn't.

## PhotoSwipe data attributes

If you set a config variable mu_add_ps_tags

	$config->mu_add_ps_tags=true

then the Textformatter will add caption and alt as data attributes on any images processed. We mostly use this for creating PhotoSwipe galleries from images in the content of a page.

To use the orignal image source file in the PhotoSwipe view then you can either pass an option 'ps_use_original' set to true for speific images, or to apply it to all images including those generated by the text formatter add the config setting

	$congfig->mu_ps_use_original

We don't load the PhotoSwipe library or initialisation script from this module so you'll need to do that yourself. Have at look at one of our old sites for hint if you're not sure.

## Analytics

You can include either a Cabin Analytics or Fathom Analytics tag (or hey, both if you want) by providing the necessary details in the Analytics section on the utils page.

To add a link to your analytics dashboard to the admin menu, then first add the address of your dashboard page to the Public Dashboard field. Then create a page under the Admin parent with the name 'analytics' and set it to use the ProcessMillcoUtils process. That menu item will then just redirect to whatever you have in the Public Dashboard field.

## Ajax endpoints

Adding php files to an /ajax/ folder in your templates directory will automatically create URL hooks for them. e.g. adding a hello-world.php file will create a URL at yousite.com/ajax/hello-world  
It's really simple and that's pretty much all it does. If you echo a JSON string in your ajax file then we use the PW url hook to return that, otherwise you'll need to deal with the response in your own file.
Benhard's [RockFrontend](https://processwire.com/modules/rock-frontend/) module has much a fancier and more configurable version of this.

## Load iframe in modal dialog

Calling:

	$mu->modialog();

in a template will render a native HTML dialog element and some js to enable you to load an inframe in a modal dialog. 
I use this almost exclusively for opening the admin edit url for a page.

To mark up a button or link to open in a dialog you need to give it the class 'edit_in_dialog'. By default we reload the page when the dialog is closed, if you don't want to do that then add a data-reload value of false to your link. So your markup will look something like:

	<a href="' . $resource->editUrl . '" class="edit_in_dialog" data-reload="false">edit this thing</a>

We don't include any CSS for the dialog by default (we have it in our skeleton CSS) but I've included some example CSS in the [example.css](example.css) file in this repository.

If you enable Admin Tweaks then we add a Save & Close button to our modal.

Again, there are a couple of separate modules that do this  eg. [AdminInModal](https://github.com/MetaTunes/AdminInModal) if you need something fancier.

## Truncate logs

You can set options to prune a log to a given number of days 

## Open Graph tags and favicon metatags

You can add the usual open graph tags by calling

	$mu->open_graph_tags();

By default this will generate summary, description and image tags from some standard fields we normally use that are named: summary / content / featured_image.
The code also looks for default OG images in assets/images called 'og_landscape.png' and 'og_square.png'. 

You can pass an array of options to the function if you want to use specify different fields or images, or if you want a particular page to always use the default images rather than one a user has uploaded. eg:

	// include open graph tags
	$og_options = [];
	$og_options['site_name'] = 'Fancy new site';
	$og_options['og_landscape_image'] = 'og_landscape.svg';
	$og_options['og_square_image'] = 'og_square.svg';
	if($page->template->name == 'home'){
		$og_options['use_default_images'] = true;
	}
	echo $mu->open_graph_tags($og_options);

To add metatags / links for favicons you can use

	echo $mu->favicons($og_options);

and to combine both favicons and OG tags you can use

	echo $mu->meta_tags($options);

# Holding page

If you enter a password in the Utils opions page then we'll pull in a holding page template. The default is a millco branded page we pull from the markup folder from this module, but if you have a file holding_page.php in the templates folder then we use that instead.

The default holding page template has a form so that non-admin users can log in if they use the password you set previously. You can just use a holding page without that form if you don't need to make the site available to non-admin users.

# Remove install files

If we detect directories or files left over from core upgrades (eg .wire-3.0.xxx, htaccess-3.0.xxx) then we give an option to remove them on the Utils process page.

# Generate reasonable passwords

You can generate a password that matches the default PW password requirements using

	$mu->reasonable_password();

By default it uses the EFF long word list (editted slightly to remove a few American spellings) to generate a passphrase with 5 words. The function can take a value for number of passwords required and options to use the long word list, a different number of words (min 2, max 20) and a diferent separator:

	$mu->ressonable_password(10,['length'=>10,'separator'=>'_','wordlist'=>'short']);

If the number of passwords requested is more than one then it returns an array of passwords instead of a single string.

Honestly I hardly ever use this. Might take it out one of these days

# Export RockMigrations 'config migrations' files

You can select fields and templates to export to slimmed down files for use in RockMigrations. This is the 'Config migrations' pattern where field and template definitions are kept in separate files in /site/RockMigrations/fields|templates 
It's dead handy.

## Auto-export on edit

Tick **RockMigrations auto-export → Export on edit** on the Utils page and any field or template you save in the ProcessWire admin is written to `site/RockMigrations/fields|templates` for you. Field context changes and fields added to / removed from a template re-export the affected templates too.

- Exports are queued and written once at the end of the request.
- A file is only rewritten when the exported config has changed (the "Exported on … by …" line is ignored), so saving without changes leaves git clean.
- Nothing is exported while RockMigrations is running its own migrations, from the CLI, or for generated system templates such as `repeater_*`.
- Results (and failures) are written to the `MillcoUtils` log.
- Renamed or deleted fields and templates leave their old file behind; delete it by hand.

# Macros

Tick helpers under Utils → Macros and run them. Each file in `MillcoUtils/macros/` returns a PHP array:

	namespace ProcessWire;

	return [
		'description' => 'Install ProcessDocumentation (admin help / docs pages)',
		'module' => 'ProcessDocumentation',
		'url' => 'https://github.com/outflux3/ProcessDocumentation/archive/refs/heads/master.zip',
		// 'moduleConfig' => ['setting' => 'value'], // optional
		// 'run' => function(MillcoUtils $mu, WireData $macro) { ... }, // optional custom logic
	];

`description` is shown in the UI. For install macros, set `module` (and optional `url` / `config`) once — MillcoUtils uses that name for the “already installed” / success / failure messages via `$mu->ensureModule()`.

Currently:

- **processDocumentation** — [ProcessDocumentation](https://processwire.com/modules/process-documentation/)
- **TextformatterEmbedMedia**
- **TextformatterLiteVideoEmbed**

Lower-level install helpers (no messages):

	$mu = wire('modules')->get('MillcoUtils');
	$mu->installModule('PagePathHistory');
	$mu->installModule('SomeModule', ['setting' => 'value'], 'https://…/master.zip');

# Things it doesn't yet but will soon.	

- [ ] Configurable CSP
- [ ] Automatic page reload that got mentioned in the PW forum.
- [x] Wire in our holding page maybe.


stephen at [millipedia.com](https://millipedia.com)