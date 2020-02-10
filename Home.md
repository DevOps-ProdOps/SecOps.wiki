
<!DOCTYPE html>
<html lang="en-US" prefix="og: http://ogp.me/ns#">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />

<title>How to Perform AWS Security Scanning and Configuration Monitoring?</title>
<meta name="robots" content="follow,index,max-snippet:-1,max-video-preview:-1,max-image-preview:large" />
<script src="/cdn-cgi/apps/head/Al8EGi65OgbY1Wq9Px9j0EilG2A.js"></script><link rel="canonical" href="https://geekflare.com/aws-vulnerability-scanner/" />
<meta property="og:locale" content="en_US">
<meta property="og:type" content="article">
<meta property="og:title" content="How to Perform AWS Security Scanning and Configuration Monitoring?">
<meta property="og:description" content="AWS (Amazon Web Services) provide robust cloud platform to host your application, infrastructure but security is is something you got to take care of yourself. There are many incidents where attacker hacks the AWS account and abuse it for their purpose or just for fun. For example &#8211; I came across this post on Quora [&hellip;]">
<meta property="og:url" content="https://geekflare.com/aws-vulnerability-scanner/">
<meta property="og:site_name" content="Geekflare">
<meta property="article:publisher" content="https://www.facebook.com/geekflare">
<meta property="article:tag" content="AWS">
<meta property="article:section" content="Cloud Computing">
<meta property="og:updated_time" content="2018-09-10T06:59:19+08:00">
<meta property="og:image" content="https://geekflare.com/wp-content/uploads/2017/09/aws-security-scanner.png">
<meta property="og:image:secure_url" content="https://geekflare.com/wp-content/uploads/2017/09/aws-security-scanner.png">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="628">
<meta property="og:image:alt" content="How to Perform AWS Security Scanning and Configuration Monitoring?">
<meta property="og:image:type" content="image/png">
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="How to Perform AWS Security Scanning and Configuration Monitoring?">
<meta name="twitter:description" content="AWS (Amazon Web Services) provide robust cloud platform to host your application, infrastructure but security is is something you got to take care of yourself. There are many incidents where attacker hacks the AWS account and abuse it for their purpose or just for fun. For example &#8211; I came across this post on Quora [&hellip;]">
<meta name="twitter:creator" content="@ConnectCK">
<meta name="twitter:image" content="https://geekflare.com/wp-content/uploads/2017/09/aws-security-scanner.png">
<script type="application/ld+json">{"@context":"https:\/\/schema.org","@type":"BlogPosting","headline":"How to Perform AWS Security Scanning and Configuration Monitoring?","description":"AWS (Amazon Web Services) provide robust cloud platform to host your application, infrastructure but security is is something you got to take care of yourself.","datePublished":"2017-10-02T16:33:26+08:00","dateModified":"2018-09-10T06:59:19+08:00","publisher":{"@type":"Organization","name":"Geekflare","logo":{"@type":"ImageObject","url":"https:\/\/geekflare.com\/wp-content\/uploads\/2018\/09\/Geekflare.png"}},"mainEntityOfPage":{"@type":"WebPage","@id":"https:\/\/geekflare.com\/aws-vulnerability-scanner\/"},"author":{"@type":"Person","name":"Chandan Kumar"},"image":{"@type":"ImageObject","url":"https:\/\/geekflare.com\/wp-content\/uploads\/2017\/09\/aws-security-scanner.png","width":1200,"height":628}}</script>

<link rel="amphtml" href="https://geekflare.com/aws-vulnerability-scanner/amp/" /><meta name="generator" content="AMP for WP 1.0.23" /><link rel='dns-prefetch' href='//s.w.org' />
<link rel="alternate" type="application/rss+xml" title="Geekflare &raquo; Feed" href="https://geekflare.com/feed/" />
<link rel="alternate" type="application/rss+xml" title="Geekflare &raquo; Comments Feed" href="https://geekflare.com/comments/feed/" />
<link rel="alternate" type="application/rss+xml" title="Geekflare &raquo; How to Perform AWS Security Scanning and Configuration Monitoring? Comments Feed" href="https://geekflare.com/aws-vulnerability-scanner/feed/" />
<link rel='stylesheet' id='geekflare-css' href='https://geekflare.com/wp-content/themes/authority-pro/style.css' type='text/css' media='all' />
<style id='geekflare-inline-css' type='text/css'>

		.single .content .entry-content > p:first-of-type {
			color: #111111;
			font-size: 28px;
			font-style: italic;
			line-height: 1.7;
			margin: 0 0 35px;
		}
		
		a,
		h4,
		button,
		input[type="button"],
		input[type="reset"],
		input[type="submit"],		
		.authority-subtitle,
		.button,
		.genesis-nav-menu .highlight a,
		.more-link,
		.entry-title a:focus,
		.entry-title a:hover,
		.genesis-nav-menu a:focus,
		.genesis-nav-menu a:hover,
		.genesis-nav-menu .current-menu-item > a,
		.genesis-nav-menu .sub-menu .current-menu-item > a:focus,
		.genesis-nav-menu .sub-menu .current-menu-item > a:hover,
		.genesis-responsive-menu .genesis-nav-menu a:focus,
		.genesis-responsive-menu .genesis-nav-menu a:hover,
		.menu-toggle:focus,
		.menu-toggle:hover,
		.site-container div.wpforms-container-full .wpforms-form input[type="submit"],
		.site-container div.wpforms-container-full .wpforms-form button[type="submit"],
		.sub-menu-toggle:focus,
		.sub-menu-toggle:hover {
			color: #ff4e00;
		}

		button,
		input[type="button"],
		input[type="reset"],
		input[type="submit"],
		.button,
		.genesis-nav-menu .highlight a,
		.more-link,
		.site-container div.wpforms-container-full .wpforms-form input[type="submit"],
		.site-container div.wpforms-container-full .wpforms-form button[type="submit"] {
			border-color: #ff4e00;
		}

		.enews-widget::after,
		.sidebar .enews-widget:nth-child(2n+1)::after {
			background: #ff4e00;
		}

		button.primary,
		input[type="button"].primary,
		input[type="reset"].primary,
		input[type="submit"].primary,
		.authority-top-banner,
		.button.primary,
		.more-link,
		.sidebar .enews-widget input[type="submit"],
		.enews-widget input[type="submit"] {
			background-color: #ff4e00;
			color: #ffffff;
		}

		.authority-top-banner a,
		.authority-top-banner a:focus,
		.authority-top-banner a:hover,
		#authority-top-banner-close,
		#authority-top-banner-close:focus,
		#authority-top-banner-close:hover {
			color: #ffffff;
		}

		.archive-pagination .pagination-next > a,
		.archive-pagination .pagination-previous > a,
		.menu-toggle,
		.sub-menu-toggle {
			border-color: #ff4e00;
			color: #ff4e00;
		}

		a.button:focus,
		a.button:hover,
		button:focus,
		button:hover,
		input[type="button"]:focus,
		input[type="button"]:hover,
		input[type="reset"]:focus,
		input[type="reset"]:hover,
		input[type="submit"]:focus,
		input[type="submit"]:hover,
		.archive-pagination li a:focus,
		.archive-pagination li a:hover,
		.archive-pagination .active a,
		.archive-pagination .pagination-next > a:focus,
		.archive-pagination .pagination-next > a:hover,
		.archive-pagination .pagination-previous > a:focus,
		.archive-pagination .pagination-previous > a:hover,
		.button:focus,
		.button:hover,
		.enews-widget input[type="submit"]:focus,
		.enews-widget input[type="submit"]:hover,
		.genesis-nav-menu .highlight a:focus,
		.genesis-nav-menu .highlight a:hover,
		.menu-toggle:focus,
		.menu-toggle:hover,
		.more-link:focus,
		.more-link:hover,
		.sidebar .enews-widget input[type="submit"]:focus,
		.sidebar .enews-widget input[type="submit"]:hover,
		.site-container div.wpforms-container-full .wpforms-form input[type="submit"]:focus,
		.site-container div.wpforms-container-full .wpforms-form input[type="submit"]:hover,
		.site-container div.wpforms-container-full .wpforms-form button[type="submit"]:focus,
		.site-container div.wpforms-container-full .wpforms-form button[type="submit"]:hover,
		.sub-menu-toggle:focus,
		.sub-menu-toggle:hover {
			background-color: #ff6214;
			border-color: #ff6214;
			color: #ffffff;
		}
		
</style>
<link rel='stylesheet' id='wp-block-library-css' href='https://geekflare.com/wp-includes/css/dist/block-library/style.min.css' type='text/css' media='all' />
<link rel='stylesheet' id='geekflare_tools_list_site_style_site_css_all_min_css-css' href='https://geekflare.com/wp-content/plugins/geekflare-tools-list/site/css/all.min.css' type='text/css' media='all' />
<link rel='stylesheet' id='dashicons-css' href='https://geekflare.com/wp-includes/css/dashicons.min.css' type='text/css' media='all' />
<link rel='stylesheet' id='gfc-front-style-css' href='https://geekflare.com/wp-content/plugins/gf_collections/assets/css/gfc_front.css' type='text/css' media='all' />
<link rel='stylesheet' id='megamenu-css' href='https://geekflare.com/wp-content/uploads/maxmegamenu/style.css' type='text/css' media='all' />
<link rel='stylesheet' id='geekflare-gutenberg-css' href='https://geekflare.com/wp-content/themes/authority-pro/lib/gutenberg/front-end.css' type='text/css' media='all' />
<style id='geekflare-gutenberg-inline-css' type='text/css'>
.ab-block-post-grid a.ab-block-post-grid-more-link,
.ab-block-post-grid .ab-post-grid-items .ab-block-post-grid-title a:focus,
.ab-block-post-grid .ab-post-grid-items .ab-block-post-grid-title a:hover,
.wp-block-image.vertical-caption figcaption a:focus,
.wp-block-image.vertical-caption figcaption a:hover {
	color: #ff4e00;
}

.site-container .ab-button,
.site-container .ab-newsletter-submit,
.site-container .ab-newsletter-submit:hover,
.site-container .wp-block-button .wp-block-button__link,
.wp-block-media-text .wp-block-media-text__media::after,
.wp-block-image.stylized-background::after {
	background-color: #ff4e00;
}

.site-container .ab-button,
.wp-block-button .wp-block-button__link:not(.has-background),
.wp-block-button .wp-block-button__link:not(.has-background):focus,
.wp-block-button .wp-block-button__link:not(.has-background):hover {
	color: #ffffff;
}

.site-container .wp-block-button.is-style-outline .wp-block-button__link {
	color: #ff4e00;
}

.site-container .wp-block-button.is-style-outline .wp-block-button__link:focus,
.site-container .wp-block-button.is-style-outline .wp-block-button__link:hover {
	color: #ff7123;
}		.site-container .has-small-font-size {
			font-size: 12px;
		}		.site-container .has-normal-font-size {
			font-size: 16px;
		}		.site-container .has-large-font-size {
			font-size: 20px;
		}		.site-container .has-larger-font-size {
			font-size: 24px;
		}		.site-container .has-theme-primary-color,
		.site-container .wp-block-button .wp-block-button__link.has-theme-primary-color,
		.site-container .wp-block-button.is-style-outline .wp-block-button__link.has-theme-primary-color {
			color: #ff4e00;
		}

		.site-container .has-theme-primary-background-color,
		.site-container .wp-block-button .wp-block-button__link.has-theme-primary-background-color,
		.site-container .wp-block-pullquote.is-style-solid-color.has-theme-primary-background-color {
			background-color: #ff4e00;
		}
</style>
<link rel='stylesheet' id='easy-social-share-buttons-css' href='https://geekflare.com/wp-content/plugins/easy-social-share-buttons3/assets/css/easy-social-share-buttons.min.css' type='text/css' media='all' />
<link rel='stylesheet' id='easy-social-share-buttons-display-methods-css' href='https://geekflare.com/wp-content/plugins/easy-social-share-buttons3/assets/css/essb-display-methods.min.css' type='text/css' media='all' />
<link rel='stylesheet' id='algolia-autocomplete-css' href='https://geekflare.com/wp-content/plugins/search-by-algolia-instant-relevant-results/includes/../css/algolia-autocomplete.css' type='text/css' media='screen' />
<link rel='stylesheet' id='prism-theme-css' href='https://geekflare.com/wp-content/plugins/ank-prism-for-wp/out/prism-css.min.css' type='text/css' media='all' />
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/geekflare-tools-list/site/js/all.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript">
/* <![CDATA[ */
var uael_script = {"post_loader":"https:\/\/geekflare.com\/wp-content\/plugins\/ultimate-elementor\/assets\/img\/post-loader.gif","url":"https:\/\/geekflare.com\/wp-admin\/admin-ajax.php","search_str":"Search:","table_not_found_str":"No matching records found","table_length_string":"Show _MENU_ Entries","uael_particles_url":"https:\/\/geekflare.com\/wp-content\/plugins\/ultimate-elementor\/assets\/min-js\/uael-particles.min.js","particles_url":"https:\/\/geekflare.com\/wp-content\/plugins\/ultimate-elementor\/assets\/lib\/particles\/particles.min.js"};
var uael = {"ajax_url":"https:\/\/geekflare.com\/wp-admin\/admin-ajax.php"};
var uaelRegistration = {"invalid_mail":"Enter valid Email!","pass_unmatch":"The specified password do not match!","required":"This Field is required!","form_nonce":"ef6a72c183","incorrect_password":"Error: The Password you have entered is incorrect.","invalid_username":"Unknown username. Check again or try your email address.","invalid_email":"Unknown email address. Check again or try your username."};
/* ]]> */
</script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-includes/js/jquery/jquery.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-includes/js/jquery/jquery-migrate.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/gf_collections/assets/js/typed.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/gf_collections/assets/js/gfc_front.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-includes/js/underscore.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript">
/* <![CDATA[ */
var _wpUtilSettings = {"ajax":{"url":"\/wp-admin\/admin-ajax.php"}};
/* ]]> */
</script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-includes/js/wp-util.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/search-by-algolia-instant-relevant-results/includes/../js/algoliasearch/algoliasearch.jquery.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/search-by-algolia-instant-relevant-results/includes/../js/autocomplete.js/autocomplete.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/search-by-algolia-instant-relevant-results/includes/../js/autocomplete-noconflict.js'></script>
<link rel='https://api.w.org/' href='https://geekflare.com/wp-json/' />
<link rel="alternate" type="application/json+oembed" href="https://geekflare.com/wp-json/oembed/1.0/embed?url=https%3A%2F%2Fgeekflare.com%2Faws-vulnerability-scanner%2F" />
<link rel="alternate" type="text/xml+oembed" href="https://geekflare.com/wp-json/oembed/1.0/embed?url=https%3A%2F%2Fgeekflare.com%2Faws-vulnerability-scanner%2F&#038;format=xml" />
<script type="a7f7c25a0c6fc357cacf1676-text/javascript">var essb_settings = {"ajax_url":"https:\/\/geekflare.com\/wp-admin\/admin-ajax.php","essb3_nonce":"1ff2232114","essb3_plugin_url":"https:\/\/geekflare.com\/wp-content\/plugins\/easy-social-share-buttons3","essb3_stats":false,"essb3_ga":false,"essb3_ga_mode":"simple","blog_url":"https:\/\/geekflare.com\/","essb3_postfloat_stay":false,"post_id":18703};</script><script type="a7f7c25a0c6fc357cacf1676-text/javascript">var algolia = {"debug":false,"application_id":"WTDH4XUUXG","search_api_key":"a411efbb98f4a0786373162d6d617634","powered_by_enabled":true,"query":"","autocomplete":{"sources":[{"index_id":"searchable_posts","index_name":"wp_searchable_posts","label":"All posts","admin_name":"All posts","position":10,"max_suggestions":5,"tmpl_suggestion":"autocomplete-post-suggestion","enabled":true}],"input_selector":"input[name='s']:not('.no-autocomplete')"},"indices":{"searchable_posts":{"name":"wp_searchable_posts","id":"searchable_posts","enabled":true,"replicas":[]}}};</script><link rel="icon" href="https://geekflare.com/wp-content/uploads/2020/01/cropped-favicon-32x32.png" sizes="32x32" />
<link rel="icon" href="https://geekflare.com/wp-content/uploads/2020/01/cropped-favicon-192x192.png" sizes="192x192" />
<link rel="apple-touch-icon-precomposed" href="https://geekflare.com/wp-content/uploads/2020/01/cropped-favicon-180x180.png" />
<meta name="msapplication-TileImage" content="https://geekflare.com/wp-content/uploads/2020/01/cropped-favicon-270x270.png" />
<style type="text/css">/** Mega Menu CSS: fs **/</style>
<script type="text/html" id="tmpl-autocomplete-header">
  <div class="autocomplete-header">
	<div class="autocomplete-header-title">{{{ data.label }}}</div>
	<div class="clear"></div>
  </div>
</script>
<script type="text/html" id="tmpl-autocomplete-post-suggestion">
  <a class="suggestion-link" href="{{ data.permalink }}" title="{{ data.post_title }}">
	<# if ( data.images.thumbnail ) { #>
	  <img class="suggestion-post-thumbnail" src="{{ data.images.thumbnail.url }}" alt="{{ data.post_title }}">
	  <# } #>
		<div class="suggestion-post-attributes">
		  <span class="suggestion-post-title">{{{ data._highlightResult.post_title.value }}}</span>
		  <# if ( data._snippetResult['content'] ) { #>
			<span class="suggestion-post-content">{{{ data._snippetResult['content'].value }}}</span>
			<# } #>
		</div>
  </a>
</script>
<script type="text/html" id="tmpl-autocomplete-term-suggestion">
  <a class="suggestion-link" href="{{ data.permalink }}" title="{{ data.name }}">
	<svg viewBox="0 0 21 21" width="21" height="21">
	  <svg width="21" height="21" viewBox="0 0 21 21">
		<path
			d="M4.662 8.72l-1.23 1.23c-.682.682-.68 1.792.004 2.477l5.135 5.135c.7.693 1.8.688 2.48.005l1.23-1.23 5.35-5.346c.31-.31.54-.92.51-1.36l-.32-4.29c-.09-1.09-1.05-2.06-2.15-2.14l-4.3-.33c-.43-.03-1.05.2-1.36.51l-.79.8-2.27 2.28-2.28 2.27zm9.826-.98c.69 0 1.25-.56 1.25-1.25s-.56-1.25-1.25-1.25-1.25.56-1.25 1.25.56 1.25 1.25 1.25z"
			fill-rule="evenodd"></path>
	  </svg>
	</svg>
	<span class="suggestion-post-title">{{{ data._highlightResult.name.value }}}</span>
  </a>
</script>
<script type="text/html" id="tmpl-autocomplete-user-suggestion">
  <a class="suggestion-link user-suggestion-link" href="{{ data.posts_url }}" title="{{ data.display_name }}">
	<# if ( data.avatar_url ) { #>
	  <img class="suggestion-user-thumbnail" src="{{ data.avatar_url }}" alt="{{ data.display_name }}">
	  <# } #>

		<span class="suggestion-post-title">{{{ data._highlightResult.display_name.value }}}</span>
  </a>
</script>
<script type="text/html" id="tmpl-autocomplete-footer">
  <div class="autocomplete-footer">
	<div class="autocomplete-footer-branding">
	  <a href="#" class="algolia-powered-by-link" title="Algolia">
		<svg width="130" viewBox="0 0 130 18" xmlns="http://www.w3.org/2000/svg">
		  <title>Search by Algolia</title>
		  <defs>
			<linearGradient x1="-36.868%" y1="134.936%" x2="129.432%" y2="-27.7%" id="a">
			  <stop stop-color="#00AEFF" offset="0%"/>
			  <stop stop-color="#3369E7" offset="100%"/>
			</linearGradient>
		  </defs>
		  <g fill="none" fill-rule="evenodd">
			<path
				d="M59.399.022h13.299a2.372 2.372 0 0 1 2.377 2.364V15.62a2.372 2.372 0 0 1-2.377 2.364H59.399a2.372 2.372 0 0 1-2.377-2.364V2.381A2.368 2.368 0 0 1 59.399.022z"
				fill="url(#a)"/>
			<path
				d="M66.257 4.56c-2.815 0-5.1 2.272-5.1 5.078 0 2.806 2.284 5.072 5.1 5.072 2.815 0 5.1-2.272 5.1-5.078 0-2.806-2.279-5.072-5.1-5.072zm0 8.652c-1.983 0-3.593-1.602-3.593-3.574 0-1.972 1.61-3.574 3.593-3.574 1.983 0 3.593 1.602 3.593 3.574a3.582 3.582 0 0 1-3.593 3.574zm0-6.418v2.664c0 .076.082.131.153.093l2.377-1.226c.055-.027.071-.093.044-.147a2.96 2.96 0 0 0-2.465-1.487c-.055 0-.11.044-.11.104l.001-.001zm-3.33-1.956l-.312-.311a.783.783 0 0 0-1.106 0l-.372.37a.773.773 0 0 0 0 1.101l.307.305c.049.049.121.038.164-.011.181-.245.378-.479.597-.697.225-.223.455-.42.707-.599.055-.033.06-.109.016-.158h-.001zm5.001-.806v-.616a.781.781 0 0 0-.783-.779h-1.824a.78.78 0 0 0-.783.779v.632c0 .071.066.12.137.104a5.736 5.736 0 0 1 1.588-.223c.52 0 1.035.071 1.534.207a.106.106 0 0 0 .131-.104z"
				fill="#FFF"/>
			<path
				d="M102.162 13.762c0 1.455-.372 2.517-1.123 3.193-.75.676-1.895 1.013-3.44 1.013-.564 0-1.736-.109-2.673-.316l.345-1.689c.783.163 1.819.207 2.361.207.86 0 1.473-.174 1.84-.523.367-.349.548-.866.548-1.553v-.349a6.374 6.374 0 0 1-.838.316 4.151 4.151 0 0 1-1.194.158 4.515 4.515 0 0 1-1.616-.278 3.385 3.385 0 0 1-1.254-.817 3.744 3.744 0 0 1-.811-1.351c-.192-.539-.29-1.504-.29-2.212 0-.665.104-1.498.307-2.054a3.925 3.925 0 0 1 .904-1.433 4.124 4.124 0 0 1 1.441-.926 5.31 5.31 0 0 1 1.945-.365c.696 0 1.337.087 1.961.191a15.86 15.86 0 0 1 1.588.332v8.456h-.001zm-5.954-4.206c0 .893.197 1.885.592 2.299.394.414.904.621 1.528.621.34 0 .663-.049.964-.142a2.75 2.75 0 0 0 .734-.332v-5.29a8.531 8.531 0 0 0-1.413-.18c-.778-.022-1.369.294-1.786.801-.411.507-.619 1.395-.619 2.223zm16.12 0c0 .719-.104 1.264-.318 1.858a4.389 4.389 0 0 1-.904 1.52c-.389.42-.854.746-1.402.975-.548.229-1.391.36-1.813.36-.422-.005-1.26-.125-1.802-.36a4.088 4.088 0 0 1-1.397-.975 4.486 4.486 0 0 1-.909-1.52 5.037 5.037 0 0 1-.329-1.858c0-.719.099-1.411.318-1.999.219-.588.526-1.09.92-1.509.394-.42.865-.741 1.402-.97a4.547 4.547 0 0 1 1.786-.338 4.69 4.69 0 0 1 1.791.338c.548.229 1.019.55 1.402.97.389.42.69.921.909 1.509.23.588.345 1.28.345 1.999h.001zm-2.191.005c0-.921-.203-1.689-.597-2.223-.394-.539-.948-.806-1.654-.806-.707 0-1.26.267-1.654.806-.394.539-.586 1.302-.586 2.223 0 .932.197 1.558.592 2.098.394.545.948.812 1.654.812.707 0 1.26-.272 1.654-.812.394-.545.592-1.166.592-2.098h-.001zm6.962 4.707c-3.511.016-3.511-2.822-3.511-3.274L113.583.926l2.142-.338v10.003c0 .256 0 1.88 1.375 1.885v1.792h-.001zm3.774 0h-2.153V5.072l2.153-.338v9.534zm-1.079-10.542c.718 0 1.304-.578 1.304-1.291 0-.714-.581-1.291-1.304-1.291-.723 0-1.304.578-1.304 1.291 0 .714.586 1.291 1.304 1.291zm6.431 1.013c.707 0 1.304.087 1.786.262.482.174.871.42 1.156.73.285.311.488.735.608 1.182.126.447.186.937.186 1.476v5.481a25.24 25.24 0 0 1-1.495.251c-.668.098-1.419.147-2.251.147a6.829 6.829 0 0 1-1.517-.158 3.213 3.213 0 0 1-1.178-.507 2.455 2.455 0 0 1-.761-.904c-.181-.37-.274-.893-.274-1.438 0-.523.104-.855.307-1.215.208-.36.487-.654.838-.883a3.609 3.609 0 0 1 1.227-.49 7.073 7.073 0 0 1 2.202-.103c.263.027.537.076.833.147v-.349c0-.245-.027-.479-.088-.697a1.486 1.486 0 0 0-.307-.583c-.148-.169-.34-.3-.581-.392a2.536 2.536 0 0 0-.915-.163c-.493 0-.942.06-1.353.131-.411.071-.75.153-1.008.245l-.257-1.749c.268-.093.668-.185 1.183-.278a9.335 9.335 0 0 1 1.66-.142l-.001-.001zm.181 7.731c.657 0 1.145-.038 1.484-.104v-2.168a5.097 5.097 0 0 0-1.978-.104c-.241.033-.46.098-.652.191a1.167 1.167 0 0 0-.466.392c-.121.169-.175.267-.175.523 0 .501.175.79.493.981.323.196.75.289 1.293.289h.001zM84.109 4.794c.707 0 1.304.087 1.786.262.482.174.871.42 1.156.73.29.316.487.735.608 1.182.126.447.186.937.186 1.476v5.481a25.24 25.24 0 0 1-1.495.251c-.668.098-1.419.147-2.251.147a6.829 6.829 0 0 1-1.517-.158 3.213 3.213 0 0 1-1.178-.507 2.455 2.455 0 0 1-.761-.904c-.181-.37-.274-.893-.274-1.438 0-.523.104-.855.307-1.215.208-.36.487-.654.838-.883a3.609 3.609 0 0 1 1.227-.49 7.073 7.073 0 0 1 2.202-.103c.257.027.537.076.833.147v-.349c0-.245-.027-.479-.088-.697a1.486 1.486 0 0 0-.307-.583c-.148-.169-.34-.3-.581-.392a2.536 2.536 0 0 0-.915-.163c-.493 0-.942.06-1.353.131-.411.071-.75.153-1.008.245l-.257-1.749c.268-.093.668-.185 1.183-.278a8.89 8.89 0 0 1 1.66-.142l-.001-.001zm.186 7.736c.657 0 1.145-.038 1.484-.104v-2.168a5.097 5.097 0 0 0-1.978-.104c-.241.033-.46.098-.652.191a1.167 1.167 0 0 0-.466.392c-.121.169-.175.267-.175.523 0 .501.175.79.493.981.318.191.75.289 1.293.289h.001zm8.682 1.738c-3.511.016-3.511-2.822-3.511-3.274L89.461.926l2.142-.338v10.003c0 .256 0 1.88 1.375 1.885v1.792h-.001z"
				fill="#182359"/>
			<path
				d="M5.027 11.025c0 .698-.252 1.246-.757 1.644-.505.397-1.201.596-2.089.596-.888 0-1.615-.138-2.181-.414v-1.214c.358.168.739.301 1.141.397.403.097.778.145 1.125.145.508 0 .884-.097 1.125-.29a.945.945 0 0 0 .363-.779.978.978 0 0 0-.333-.747c-.222-.204-.68-.446-1.375-.725-.716-.29-1.221-.621-1.515-.994-.294-.372-.44-.82-.44-1.343 0-.655.233-1.171.698-1.547.466-.376 1.09-.564 1.875-.564.752 0 1.5.165 2.245.494l-.408 1.047c-.698-.294-1.321-.44-1.869-.44-.415 0-.73.09-.945.271a.89.89 0 0 0-.322.717c0 .204.043.379.129.524.086.145.227.282.424.411.197.129.551.299 1.063.51.577.24.999.464 1.268.671.269.208.466.442.591.704.125.261.188.569.188.924l-.001.002zm3.98 2.24c-.924 0-1.646-.269-2.167-.808-.521-.539-.782-1.281-.782-2.226 0-.97.242-1.733.725-2.288.483-.555 1.148-.833 1.993-.833.784 0 1.404.238 1.858.714.455.476.682 1.132.682 1.966v.682H7.357c.018.577.174 1.02.467 1.329.294.31.707.465 1.241.465.351 0 .678-.033.98-.099a5.1 5.1 0 0 0 .975-.33v1.026a3.865 3.865 0 0 1-.935.312 5.723 5.723 0 0 1-1.08.091l.002-.001zm-.231-5.199c-.401 0-.722.127-.964.381s-.386.625-.432 1.112h2.696c-.007-.491-.125-.862-.354-1.115-.229-.252-.544-.379-.945-.379l-.001.001zm7.692 5.092l-.252-.827h-.043c-.286.362-.575.608-.865.739-.29.131-.662.196-1.117.196-.584 0-1.039-.158-1.367-.473-.328-.315-.491-.761-.491-1.337 0-.612.227-1.074.682-1.386.455-.312 1.148-.482 2.079-.51l1.026-.032v-.317c0-.38-.089-.663-.266-.851-.177-.188-.452-.282-.824-.282-.304 0-.596.045-.876.134a6.68 6.68 0 0 0-.806.317l-.408-.902a4.414 4.414 0 0 1 1.058-.384 4.856 4.856 0 0 1 1.085-.132c.756 0 1.326.165 1.711.494.385.329.577.847.577 1.552v4.002h-.902l-.001-.001zm-1.88-.859c.458 0 .826-.128 1.104-.384.278-.256.416-.615.416-1.077v-.516l-.763.032c-.594.021-1.027.121-1.297.298s-.406.448-.406.814c0 .265.079.47.236.615.158.145.394.218.709.218h.001zm7.557-5.189c.254 0 .464.018.628.054l-.124 1.176a2.383 2.383 0 0 0-.559-.064c-.505 0-.914.165-1.227.494-.313.329-.47.757-.47 1.284v3.105h-1.262V7.218h.988l.167 1.047h.064c.197-.354.454-.636.771-.843a1.83 1.83 0 0 1 1.023-.312h.001zm4.125 6.155c-.899 0-1.582-.262-2.049-.787-.467-.525-.701-1.277-.701-2.259 0-.999.244-1.767.733-2.304.489-.537 1.195-.806 2.119-.806.627 0 1.191.116 1.692.349l-.381 1.015c-.534-.208-.974-.312-1.321-.312-1.028 0-1.542.682-1.542 2.046 0 .666.128 1.166.384 1.501.256.335.631.502 1.125.502a3.23 3.23 0 0 0 1.595-.419v1.101a2.53 2.53 0 0 1-.722.285 4.356 4.356 0 0 1-.932.086v.002zm8.277-.107h-1.268V9.506c0-.458-.092-.8-.277-1.026-.184-.226-.477-.338-.878-.338-.53 0-.919.158-1.168.475-.249.317-.373.848-.373 1.593v2.949h-1.262V4.801h1.262v2.122c0 .34-.021.704-.064 1.09h.081a1.76 1.76 0 0 1 .717-.666c.306-.158.663-.236 1.072-.236 1.439 0 2.159.725 2.159 2.175v3.873l-.001-.001zm7.649-6.048c.741 0 1.319.269 1.732.806.414.537.62 1.291.62 2.261 0 .974-.209 1.732-.628 2.275-.419.542-1.001.814-1.746.814-.752 0-1.336-.27-1.751-.811h-.086l-.231.704h-.945V4.801h1.262v1.987l-.021.655-.032.553h.054c.401-.591.992-.886 1.772-.886zm-.328 1.031c-.508 0-.875.149-1.098.448-.224.299-.339.799-.346 1.501v.086c0 .723.115 1.247.344 1.571.229.324.603.486 1.123.486.448 0 .787-.177 1.018-.532.231-.354.346-.867.346-1.536 0-1.35-.462-2.025-1.386-2.025l-.001.001zm3.244-.924h1.375l1.209 3.368c.183.48.304.931.365 1.354h.043c.032-.197.091-.436.177-.717.086-.281.541-1.616 1.364-4.004h1.364l-2.541 6.73c-.462 1.235-1.232 1.853-2.31 1.853-.279 0-.551-.03-.816-.091v-.999c.19.043.406.064.65.064.609 0 1.037-.353 1.284-1.058l.22-.559-2.385-5.941h.001z"
				fill="#1D3657"/>
		  </g>
		</svg>
	  </a>
	</div>
  </div>
</script>
<script type="text/html" id="tmpl-autocomplete-empty">
  <div class="autocomplete-empty">
	  No results matched your query 	<span class="empty-query">"{{ data.query }}"</span>
  </div>
</script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript">
  jQuery(function () {
	/* init Algolia client */
	var client = algoliasearch(algolia.application_id, algolia.search_api_key);

	/* setup default sources */
	var sources = [];
	jQuery.each(algolia.autocomplete.sources, function (i, config) {
	  var suggestion_template = wp.template(config['tmpl_suggestion']);
	  sources.push({
		source: algoliaAutocomplete.sources.hits(client.initIndex(config['index_name']), {
		  hitsPerPage: config['max_suggestions'],
		  attributesToSnippet: [
			'content:10'
		  ],
		  highlightPreTag: '__ais-highlight__',
		  highlightPostTag: '__/ais-highlight__'
		}),
		templates: {
		  header: function () {
			return wp.template('autocomplete-header')({
			  label: _.escape(config['label'])
			});
		  },
		  suggestion: function (hit) {
      if(hit.escaped === true) {
        return suggestion_template(hit);
      }
      hit.escaped = true;

			for (var key in hit._highlightResult) {
			  /* We do not deal with arrays. */
			  if (typeof hit._highlightResult[key].value !== 'string') {
				continue;
			  }
			  hit._highlightResult[key].value = _.escape(hit._highlightResult[key].value);
			  hit._highlightResult[key].value = hit._highlightResult[key].value.replace(/__ais-highlight__/g, '<em>').replace(/__\/ais-highlight__/g, '</em>');
			}

			for (var key in hit._snippetResult) {
			  /* We do not deal with arrays. */
			  if (typeof hit._snippetResult[key].value !== 'string') {
				continue;
			  }

			  hit._snippetResult[key].value = _.escape(hit._snippetResult[key].value);
			  hit._snippetResult[key].value = hit._snippetResult[key].value.replace(/__ais-highlight__/g, '<em>').replace(/__\/ais-highlight__/g, '</em>');
			}

			return suggestion_template(hit);
		  }
		}
	  });

	});

	/* Setup dropdown menus */
	jQuery(algolia.autocomplete.input_selector).each(function (i) {
	  var $searchInput = jQuery(this);

	  var config = {
		debug: algolia.debug,
		hint: false,
		openOnFocus: true,
		appendTo: 'body',
		templates: {
		  empty: wp.template('autocomplete-empty')
		}
	  };

	  if (algolia.powered_by_enabled) {
		config.templates.footer = wp.template('autocomplete-footer');
	  }

	  /* Instantiate autocomplete.js */
	  var autocomplete = algoliaAutocomplete($searchInput[0], config, sources)
	  .on('autocomplete:selected', function (e, suggestion) {
		/* Redirect the user when we detect a suggestion selection. */
		window.location.href = suggestion.permalink;
	  });

	  /* Force the dropdown to be re-drawn on scroll to handle fixed containers. */
	  jQuery(window).scroll(function() {
		if(autocomplete.autocomplete.getWrapper().style.display === "block") {
		  autocomplete.autocomplete.close();
		  autocomplete.autocomplete.open();
		}
	  });
	});

	jQuery(document).on("click", ".algolia-powered-by-link", function (e) {
	  e.preventDefault();
	  window.location = "https://www.algolia.com/?utm_source=WordPress&utm_medium=extension&utm_content=" + window.location.hostname + "&utm_campaign=poweredby";
	});
  });
</script>
</head>
<body class="post-template-default single single-post postid-18703 single-format-standard wp-custom-logo wp-embed-responsive mega-menu-primary header-image header-full-width full-width-content genesis-breadcrumbs-hidden has-featured-image elementor-default"><ul class="genesis-skip-link"><li><a href="#genesis-content" class="screen-reader-shortcut"> Skip to main content</a></li><li><a href="#footer" class="screen-reader-shortcut"> Skip to footer</a></li></ul><div class="site-container"><h2 id="additional-menu-label" class="screen-reader-text">Additional menu</h2><header class="site-header"><div class="wrap"><div class="title-area"><a href="https://geekflare.com/" class="custom-logo-link" rel="home"><img width="548" height="110" src="https://geekflare.com/wp-content/uploads/2018/09/Geekflare.png" class="custom-logo" alt="Geekflare" /></a><p class="site-title">Geekflare</p><p class="site-description">Technology Blog, Web Tools and Resources to Supercharge Site and Business</p></div> <div class="custom-search head-custom-search">
<form class="search-form" method="get" action="https://geekflare.com/" role="search"><label class="search-form-label screen-reader-text" for="searchform-1">Search this website</label><input class="search-form-input" type="search" name="s" id="searchform-1" placeholder="Search this website"><input class="search-form-submit" type="submit" value="Search"><meta content="https://geekflare.com/?s={s}"></form> </div>
<div class="header-icons">
<span class="search-box">
<a class="search-icon" href="javascript:void(0)">
<i class="dashicons dashicons-search"></i>
</a>
</span>
</div>
<nav class="nav-primary" aria-label="Main" id="genesis-nav-primary"><div class="wrap"><div id="mega-menu-wrap-primary" class="mega-menu-wrap"><div class="mega-menu-toggle"><div class="mega-toggle-blocks-left"><div class='mega-toggle-block mega-menu-toggle-block mega-toggle-block-1' id='mega-toggle-block-1' tabindex='0'><span class='mega-toggle-label' role='button' aria-expanded='false'><span class='mega-toggle-label-closed'>MENU</span><span class='mega-toggle-label-open'>MENU</span></span></div></div><div class="mega-toggle-blocks-center"></div><div class="mega-toggle-blocks-right"><div class='mega-toggle-block mega-menu-toggle-block mega-toggle-block-2' id='mega-toggle-block-2' tabindex='0'><span class='mega-toggle-label' role='button' aria-expanded='false'><span class='mega-toggle-label-closed'>MENU</span><span class='mega-toggle-label-open'>MENU</span></span></div></div></div><ul id="mega-menu-primary" class="mega-menu max-mega-menu mega-menu-horizontal mega-no-js" data-event="hover_intent" data-effect="slide" data-effect-speed="400" data-effect-mobile="disabled" data-effect-speed-mobile="0" data-panel-width=".site-inner" data-mobile-force-width="false" data-second-click="go" data-document-click="collapse" data-vertical-behaviour="standard" data-breakpoint="600" data-unbind="true"><li class='mega-menu-item mega-menu-item-type-post_type mega-menu-item-object-page mega-menu-item-has-children mega-menu-megamenu mega-align-bottom-left mega-menu-grid mega-hide-arrow mega-has-icon mega-icon-left mega-menu-item-23178' id='mega-menu-item-23178'><a class="dashicons-media-document mega-menu-link" href="https://geekflare.com/articles/" aria-haspopup="true" aria-expanded="false" tabindex="0">Articles<span class="mega-indicator"></span></a>
<ul class="mega-sub-menu">
<li class='mega-menu-row mega-geekflare geekflare' id='mega-menu-23178-0'>
<ul class="mega-sub-menu">
<li class='mega-menu-column mega-menu-columns-1-of-3' id='mega-menu-23178-0-0'>
<ul class="mega-sub-menu">
<li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-category mega-current-post-ancestor mega-current-menu-parent mega-current-post-parent mega-menu-item-22947' id='mega-menu-item-22947'><a class="mega-menu-link" href="https://geekflare.com/category/security/">Security</a></li><li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-category mega-menu-item-22948' id='mega-menu-item-22948'><a class="mega-menu-link" href="https://geekflare.com/category/sysadmin/">Sysadmin</a></li><li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-category mega-menu-item-22945' id='mega-menu-item-22945'><a class="mega-menu-link" href="https://geekflare.com/category/development/">Development</a></li><li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-category mega-current-post-ancestor mega-current-menu-parent mega-current-post-parent mega-menu-item-22944' id='mega-menu-item-22944'><a class="mega-menu-link" href="https://geekflare.com/category/cloud/">Cloud Computing</a></li><li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-post_tag mega-menu-item-34538' id='mega-menu-item-34538'><a class="mega-menu-link" href="https://geekflare.com/tag/api/">API</a></li><li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-category mega-menu-item-34526' id='mega-menu-item-34526'><a class="mega-menu-link" href="https://geekflare.com/category/hosting/">Hosting</a></li> </ul>
</li><li class='mega-menu-column mega-menu-columns-1-of-3' id='mega-menu-23178-0-1'>
<ul class="mega-sub-menu">
<li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-category mega-menu-item-34532' id='mega-menu-item-34532'><a class="mega-menu-link" href="https://geekflare.com/category/apache/">Apache HTTP</a></li><li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-category mega-menu-item-34531' id='mega-menu-item-34531'><a class="mega-menu-link" href="https://geekflare.com/category/nginx/">Nginx</a></li><li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-category mega-menu-item-34533' id='mega-menu-item-34533'><a class="mega-menu-link" href="https://geekflare.com/category/websphere/">WebSphere</a></li><li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-post_tag mega-menu-item-34534' id='mega-menu-item-34534'><a class="mega-menu-link" href="https://geekflare.com/tag/docker/">Docker</a></li><li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-category mega-menu-item-34523' id='mega-menu-item-34523'><a class="mega-menu-link" href="https://geekflare.com/category/career/">Career</a></li><li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-post_tag mega-menu-item-34537' id='mega-menu-item-34537'><a class="mega-menu-link" href="https://geekflare.com/tag/open-source/">Open Source</a></li> </ul>
</li><li class='mega-menu-column mega-menu-columns-1-of-3' id='mega-menu-23178-0-2'>
<ul class="mega-sub-menu">
<li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-category mega-menu-item-34521' id='mega-menu-item-34521'><a class="mega-menu-link" href="https://geekflare.com/category/wordpress/">WordPress</a></li><li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-category mega-menu-item-34528' id='mega-menu-item-34528'><a class="mega-menu-link" href="https://geekflare.com/category/startup/">Startup</a></li><li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-category mega-menu-item-34525' id='mega-menu-item-34525'><a class="mega-menu-link" href="https://geekflare.com/category/marketing/">Digital Marketing</a></li><li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-category mega-menu-item-34524' id='mega-menu-item-34524'><a class="mega-menu-link" href="https://geekflare.com/category/design/">Design</a></li><li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-post_tag mega-menu-item-34536' id='mega-menu-item-34536'><a class="mega-menu-link" href="https://geekflare.com/tag/seo/">SEO</a></li><li class='mega-menu-item mega-menu-item-type-taxonomy mega-menu-item-object-category mega-menu-item-34530' id='mega-menu-item-34530'><a class="mega-menu-link" href="https://geekflare.com/category/smart-device/">Smart Device</a></li> </ul>
</li> </ul>
</li></ul>
</li><li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-has-children mega-menu-megamenu mega-align-bottom-left mega-menu-grid mega-hide-arrow mega-has-icon mega-icon-left mega-menu-item-18148' id='mega-menu-item-18148'><a class="dashicons-admin-tools mega-menu-link" href="https://gf.dev" aria-haspopup="true" aria-expanded="false" tabindex="0">Tools<span class="mega-indicator"></span></a>
<ul class="mega-sub-menu">
<li class='mega-menu-row mega-geekflare-tools geekflare-tools' id='mega-menu-18148-0'>
<ul class="mega-sub-menu">
<li class='mega-menu-column mega-menu-columns-1-of-3' id='mega-menu-18148-0-0'>
<ul class="mega-sub-menu">
<li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-has-children mega-has-icon mega-icon-left mega-menu-item-28299' id='mega-menu-item-28299'><a class="dashicons-shield mega-menu-link" href="https://gf.dev/toolbox">Security<span class="mega-indicator"></span></a>
<ul class="mega-sub-menu">
<li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-28300' id='mega-menu-item-28300'><a class="mega-menu-link" href="https://gf.dev/secure-headers-test">Secure Header Test</a></li><li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-28301' id='mega-menu-item-28301'><a class="mega-menu-link" href="https://gf.dev/tls-test">TLS 1.3 Test</a></li><li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-28302' id='mega-menu-item-28302'><a class="mega-menu-link" href="https://gf.dev/tls-scanner">TLS Scanner</a></li><li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-34108' id='mega-menu-item-34108'><a class="mega-menu-link" href="https://gf.dev/wordpress-security-scanner">WP Security Scanner</a></li><li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-28303' id='mega-menu-item-28303'><a class="mega-menu-link" href="https://gf.dev/dnssec-test">DNSSEC Test</a></li><li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-28304' id='mega-menu-item-28304'><a class="mega-menu-link" href="https://gf.dev/blacklist-test">Blacklist Lookup</a></li> </ul>
</li> </ul>
</li><li class='mega-menu-column mega-menu-columns-1-of-3' id='mega-menu-18148-0-1'>
<ul class="mega-sub-menu">
<li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-has-children mega-has-icon mega-icon-left mega-menu-item-28305' id='mega-menu-item-28305'><a class="dashicons-performance mega-menu-link" href="https://gf.dev/toolbox">Performance<span class="mega-indicator"></span></a>
<ul class="mega-sub-menu">
<li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-28308' id='mega-menu-item-28308'><a class="mega-menu-link" href="https://gf.dev/website-audit">Website Audit</a></li><li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-28306' id='mega-menu-item-28306'><a class="mega-menu-link" href="https://gf.dev/http2-test">HTTP/2 Test</a></li><li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-33435' id='mega-menu-item-33435'><a class="mega-menu-link" href="https://gf.dev/http3-test">HTTP/3 Test</a></li><li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-28307' id='mega-menu-item-28307'><a class="mega-menu-link" href="https://gf.dev/ttfb-test">TTFB Test</a></li> </ul>
</li> </ul>
</li><li class='mega-menu-column mega-menu-columns-1-of-3' id='mega-menu-18148-0-2'>
<ul class="mega-sub-menu">
<li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-has-children mega-has-icon mega-icon-left mega-menu-item-28309' id='mega-menu-item-28309'><a class="dashicons-admin-site mega-menu-link" href="https://gf.dev/toolbox">DNS/IP<span class="mega-indicator"></span></a>
<ul class="mega-sub-menu">
<li class='mega-menu-item mega-menu-item-type-post_type mega-menu-item-object-page mega-menu-item-30326' id='mega-menu-item-30326'><a class="mega-menu-link" href="https://geekflare.com/online-ping-test/">DNS Lookup</a></li><li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-28312' id='mega-menu-item-28312'><a class="mega-menu-link" href="https://gf.dev/traceroute-test">Traceroute Test</a></li><li class='mega-menu-item mega-menu-item-type-post_type mega-menu-item-object-page mega-menu-item-30327' id='mega-menu-item-30327'><a class="mega-menu-link" href="https://geekflare.com/online-ping-test/">Ping Test</a></li><li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-28313' id='mega-menu-item-28313'><a class="mega-menu-link" href="https://gf.dev/port-scanner">Port Scanner</a></li><li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-28314' id='mega-menu-item-28314'><a class="mega-menu-link" href="https://gf.dev/ip-location-lookup">IP Location</a></li><li class='mega-menu-item mega-menu-item-type-custom mega-menu-item-object-custom mega-menu-item-28315' id='mega-menu-item-28315'><a class="mega-menu-link" href="https://gf.dev/whois-hosting">Whois Hosting</a></li> </ul>
</li> </ul>
</li> </ul>
</li></ul>
</li></ul></div></div></nav></div></header><div class="after-header widget-area"><section id="text-42" class="widget widget_text"><div class="widget-wrap"> <div class="textwidget"><div id="waldo-tag-915"></div>
</div>
</div></section>
</div><div class="site-inner"><h1 class="entry-title">How to Perform AWS Security Scanning and Configuration Monitoring?</h1>
<div class="authority-featured-image"><img width="1200" height="385" src="https://geekflare.com/wp-content/uploads/2017/09/aws-security-scanner-1200x385.png" class="authority-single-image" alt="" srcset="https://geekflare.com/wp-content/uploads/2017/09/aws-security-scanner-1200x385.png 1200w, https://geekflare.com/wp-content/uploads/2017/09/aws-security-scanner-495x160.png 495w, https://geekflare.com/wp-content/uploads/2017/09/aws-security-scanner-820x264.png 820w, https://geekflare.com/wp-content/uploads/2017/09/aws-security-scanner-360x116.png 360w, https://geekflare.com/wp-content/uploads/2017/09/aws-security-scanner-500x160.png 500w, https://geekflare.com/wp-content/uploads/2017/09/aws-security-scanner-493x159.png 493w, https://geekflare.com/wp-content/uploads/2017/09/aws-security-scanner-840x270.png 840w" sizes="(max-width: 1200px) 100vw, 1200px" /></div><div class="content-sidebar-wrap"><div class="before-content-widget-area"><section id="text-14" class="widget widget_text"><div class="widget-wrap"> <div class="textwidget"><p><center><a href="https://www.netsparker.com/scan-website-security-issues/?utm_source=geekflare&amp;utm_medium=cpc&amp;utm_campaign=article" target="_blank" rel="noopener noreferrer">Netsparker Web Application Security Scanner</a> &#8211; the only solution that delivers automatic verification of vulnerabilities with Proof-Based Scanning™.</center></p>
</div>
</div></section>
</div><main class="content" id="genesis-content"><p class="entry-meta"><span class="author-avatar"><img alt='' src='https://geekflare.com/wp-content/uploads/2018/05/Chandan-64x64.png' srcset='https://geekflare.com/wp-content/uploads/2018/05/Chandan-128x128.png 2x' class='avatar avatar-64 photo' height='64' width='64' /></span><span class="metadata">by <span class="entry-author"><a href="https://geekflare.com/author/chandan/" class="entry-author-link" rel="author"><span class="entry-author-name">Chandan Kumar</span></a></span> | <time class="entry-modified-time" datetime="2018-09-10T06:59:19+08:00">September 10, 2018</time> | <span class="entry-categories"><a href="https://geekflare.com/category/cloud/" rel="category tag">Cloud Computing</a>, <a href="https://geekflare.com/category/security/" rel="category tag">Security</a></span></span></p><article class="post-18703 post type-post status-publish format-standard has-post-thumbnail category-cloud category-security tag-aws entry"><header class="entry-header"></header><div class="entry-content"><div class="essb_links essb_displayed_postfloat essb_share essb_template_round-retina essb_template_modern-light-retina essb_1180937854 print-no" id="essb_displayed_postfloat_1180937854" data-essb-postid="18703" data-essb-position="postfloat" data-essb-button-style="icon" data-essb-template="round-retina essb_template_modern-light-retina" data-essb-counter-pos="hidden" data-essb-url="https://geekflare.com/aws-vulnerability-scanner/" data-essb-twitter-url="https://geekflare.com/aws-vulnerability-scanner/" data-essb-instance="1180937854">
<ul class="essb_links_list essb_force_hide_name essb_force_hide">
<li class="essb_item essb_link_twitter nolightbox"> <a href="#" title="" onclick="if (!window.__cfRLUnblockHandlers) return false; essb.window(&#39;https://twitter.com/intent/tweet?text=How+to+Perform+AWS+Security+Scanning+and+Configuration+Monitoring%3F&amp;url=https://geekflare.com/aws-vulnerability-scanner/&amp;counturl=https://geekflare.com/aws-vulnerability-scanner/&#39;,&#39;twitter&#39;,&#39;1180937854&#39;); return false;" target="_blank" rel="nofollow" class="nolightbox" data-cf-modified-a7f7c25a0c6fc357cacf1676-=""><span class="essb_icon essb_icon_twitter"></span><span class="essb_network_name essb_noname"></span></a></li>
<li class="essb_item essb_link_facebook nolightbox"> <a href="https://www.facebook.com/sharer/sharer.php?u=https://geekflare.com/aws-vulnerability-scanner/&#038;t=How+to+Perform+AWS+Security+Scanning+and+Configuration+Monitoring%3F" title="" onclick="if (!window.__cfRLUnblockHandlers) return false; essb.window(&#39;https://www.facebook.com/sharer/sharer.php?u=https://geekflare.com/aws-vulnerability-scanner/&#038;t=How+to+Perform+AWS+Security+Scanning+and+Configuration+Monitoring%3F&#39;,&#39;facebook&#39;,&#39;1180937854&#39;); return false;" target="_blank" rel="nofollow" class="nolightbox" data-cf-modified-a7f7c25a0c6fc357cacf1676-=""><span class="essb_icon essb_icon_facebook"></span><span class="essb_network_name essb_noname"></span></a></li>
<li class="essb_item essb_link_linkedin nolightbox"> <a href="https://www.linkedin.com/shareArticle?mini=true&amp;ro=true&amp;trk=EasySocialShareButtons&amp;title=How+to+Perform+AWS+Security+Scanning+and+Configuration+Monitoring%3F&amp;url=https://geekflare.com/aws-vulnerability-scanner/" title="" onclick="if (!window.__cfRLUnblockHandlers) return false; essb.window(&#39;https://www.linkedin.com/shareArticle?mini=true&amp;ro=true&amp;trk=EasySocialShareButtons&amp;title=How+to+Perform+AWS+Security+Scanning+and+Configuration+Monitoring%3F&amp;url=https://geekflare.com/aws-vulnerability-scanner/&#39;,&#39;linkedin&#39;,&#39;1180937854&#39;); return false;" target="_blank" rel="nofollow" class="nolightbox" data-cf-modified-a7f7c25a0c6fc357cacf1676-=""><span class="essb_icon essb_icon_linkedin"></span><span class="essb_network_name essb_noname"></span></a></li>
</ul>
</div>
<p><strong>AWS</strong> (Amazon Web Services) provide robust cloud platform to host your application, infrastructure but security is is something you got to take care of yourself.</p>
<p>There are many incidents where <a href="https://geekflare.com/real-time-cyber-attacks/">attacker</a> hacks the AWS account and <strong>abuse it for their purpose or just for fun</strong>.</p>
<p>For example &#8211; I came across this post on Quora where user&#8217;s <a href="https://www.quora.com/My-AWS-account-was-hacked-and-I-have-a-50-000-bill-how-can-I-reduce-the-amount-I-need-to-pay" rel="nofollow noopener" target="_blank">AWS account was hacked and received $50,000 bill</a>.</p>
<p>A single sensitive information leakage can cost you heavily and damage the reputation.</p>
<p>So how do you ensure you&#8217;ve taken all the <strong>necessary steps to protect AWS account</strong>?</p>
<p>One way you can do is to follow industry security guidelines <strong>manually</strong> which is time-consuming and prone to human error.</p>
<p>Or you can use the following SaaS (Software-as-a-service) to <strong>automatically</strong> audit your AWS platform for the security loophole and misconfiguration.</p>
<p><strong>Note</strong>: Below vulnerability scanner are specifically for AWS Cloud and not for <a href="https://geekflare.com/saas-web-vulnerability-scanner/">website or web applications</a>.</p>
<p>Let&#8217;s explore what options we have&#8230;</p>
<div id="toc_container" class="toc_transparent no_bullets"><p class="toc_title">AWS Security Scanners</p><ul class="toc_list"><li><a href="#1-Alien-Vault">1. Alien Vault</a></li><li><a href="#2-CloudSploit">2. CloudSploit</a></li><li><a href="#3-Evident">3. Evident</a></li><li><a href="#4-Threat-Stack">4. Threat Stack</a></li><li><a href="#5-Detectify">5. Detectify</a></li><li><a href="#6-Skyhigh">6. Skyhigh</a></li><li><a href="#7-Qualys">7. Qualys</a></li><li><a href="#8-Scout2">8. Scout2</a></li><li><a href="#9-Alert-Logic">9. Alert Logic</a></li><li><a href="#10-AWS-Trusted-Advisor">10. AWS Trusted Advisor</a></li><li><a href="#11-Security-Monkey">11. Security Monkey</a></li></ul></div>
<h2><span id="1-Alien-Vault">1. Alien Vault</span></h2>
<p><a href="https://www.alienvault.com/solutions/aws-siem" rel="nofollow noopener" target="_blank">Alien Vault USM</a> (Unified Security Management), one of the market leaders in SIEM (Security Information and Event management) solution for AWS.</p>
<p>USM is a single security monitoring platform to provide visibility of what&#8217;s happening so you can take full control of AWS cloud and manage risk.</p>
<p><img class="alignnone size-full wp-image-18708" src="https://geekflare.com/wp-content/uploads/2017/09/alien-vault-usm.png" alt width="656" height="274" srcset="https://geekflare.com/wp-content/uploads/2017/09/alien-vault-usm.png 656w, https://geekflare.com/wp-content/uploads/2017/09/alien-vault-usm-632x264.png 632w" sizes="(max-width: 656px) 100vw, 656px" title="alien vault usm"></p>
<p>Some of the essential inbuilt features are:</p>
<ul>
<li>Monitoring &amp; alerting for S3 &amp; ELB logs, CloudTrail, File integrity, VPC flow</li>
<li>Event correlation</li>
<li>Asset discovery using network, API, software &amp; service</li>
<li>Vulnerability scanning for network, cloud &amp; infrastructure</li>
<li>Intrusion detection for cloud, network, host</li>
</ul>
<p>Alien Vault provides <strong>actionable threat intelligence</strong> which is powered by OTX (Open threat intelligence). It works with Amazon shared responsibility model.</p>
<p>With the help of <strong>AWS-native sensors</strong>, you can detect whenever suspicious instance provisioned, new user, get created, security group modified, etc.</p>
<p>Alien Vault <a href="https://www.alienvault.com/products/usm-anywhere/free-trial" rel="nofollow noopener" target="_blank">offers 14 days FREE trial</a>.</p>
<h2><span id="2-CloudSploit">2. CloudSploit</span></h2>
<p><a href="https://cloudsploit.com/" rel="nofollow noopener" target="_blank">CloudSploit</a> is capable of detecting hundreds of threats in AWS account by automated security scanning and configuration monitoring.</p>
<p><img class="alignnone size-full wp-image-18737" src="https://geekflare.com/wp-content/uploads/2017/09/cloudspoilt-results.png" alt width="800" height="487" srcset="https://geekflare.com/wp-content/uploads/2017/09/cloudspoilt-results.png 800w, https://geekflare.com/wp-content/uploads/2017/09/cloudspoilt-results-434x264.png 434w" sizes="(max-width: 800px) 100vw, 800px" title="cloudspoilt results"></p>
<p>You can use CloudSploit in every AWS regions, and it&#8217;s not just provide scanning results but also the <strong>recommendation to fix the issues</strong>.</p>
<p><img class="alignnone size-full wp-image-18736" src="https://geekflare.com/wp-content/uploads/2017/09/cloudspoilt.png" alt width="800" height="266" srcset="https://geekflare.com/wp-content/uploads/2017/09/cloudspoilt.png 800w, https://geekflare.com/wp-content/uploads/2017/09/cloudspoilt-794x264.png 794w" sizes="(max-width: 800px) 100vw, 800px" title="cloudspoilt"></p>
<p>CloudSploit offer <strong>API</strong> which is useful if you are looking to integrate security scanning in your application. A good thing is you don&#8217;t need to install any agent on your <a href="https://geekflare.com/best-open-source-monitoring-software/">server to be monitored</a>.</p>
<p>You can get it started in <strong>FREE for unlimited on-demand scans</strong>. And if you are looking for an automated scan, risk finding emails, real-time event streams, etc. then you got to pay for it.</p>
<h2><span id="3-Evident">3. Evident</span></h2>
<p><a href="https://evident.io/cloud-security-compliance-for-aws/" rel="nofollow noopener" target="_blank">Evident </a>let you see what&#8217;s happening in your AWS account in all the regions and services. Evident checks against <strong>more than 100 security best practice</strong> to detect changes in real-time.</p>
<p>If you are looking to make your cloud environment <strong>compliant</strong> with SOC 2, HIPPA, FedRAMP, PCI, ISO 27001 then compliance assessment &amp;  reporting is easy with Evident.</p>
<h2><span id="4-Threat-Stack">4. Threat Stack</span></h2>
<p><a href="https://www.threatstack.com/platform/" rel="nofollow noopener" target="_blank">Threat Stack</a> platform scan and let you monitor multiple AWS accounts in a central dashboard. Compare the security policies with AWS best and industry benchmark for EC2, IAM, RDS, and S3.</p>
<p><img class="alignnone size-full wp-image-18741" src="https://geekflare.com/wp-content/uploads/2017/09/threat-stack.png" alt width="785" height="486" srcset="https://geekflare.com/wp-content/uploads/2017/09/threat-stack.png 785w, https://geekflare.com/wp-content/uploads/2017/09/threat-stack-426x264.png 426w" sizes="(max-width: 785px) 100vw, 785px" title="threat stack"></p>
<p>Scheduling scan and integrating the alerting with Slack, PagerDuty is possible.</p>
<p>By integrating with CloudTrail, you can have <strong>full visibility and be notified of unauthorized changes</strong> in AWS resources.</p>
<h2><span id="5-Detectify">5. Detectify</span></h2>
<p><a href="https://geekflare.com/detectify-security-scanner/">Detectify</a> is known for <strong>finding web application vulnerability</strong>, but recently they have included S3 misconfiguration scanning. So if you are using AWS just for S3 and need web application + S3 security checks, then you can leverage Detectify.</p>
<p><img class="alignnone size-full wp-image-18743" src="https://geekflare.com/wp-content/uploads/2017/09/aws-s3-detectify.png" alt width="768" height="348" srcset="https://geekflare.com/wp-content/uploads/2017/09/aws-s3-detectify.png 768w, https://geekflare.com/wp-content/uploads/2017/09/aws-s3-detectify-583x264.png 583w" sizes="(max-width: 768px) 100vw, 768px" title="aws s3 detectify"></p>
<p>As I write, <a href="https://detectify.com/" rel="nofollow noopener" target="_blank">Detectify</a> checks the following six types of vulnerabilities in AWS S3.</p>
<ul>
<li>Full anonymous access</li>
<li>Arbitrary file listing</li>
<li>Blind uploads</li>
<li>Arbitrary file upload and exposures</li>
<li>ACL/PCL information leakage</li>
<li>Arbitrary read/write of objects</li>
</ul>
<h2><span id="6-Skyhigh">6. Skyhigh</span></h2>
<p><a href="https://www.skyhighnetworks.com/product/skyhigh-for-amazon-web-services/" rel="nofollow noopener" target="_blank">Skyhigh</a>, provide comprehensive security monitoring, auditing, compliance, and remediation for AWS infrastructure.</p>
<p><img class="alignnone size-full wp-image-18766" src="https://geekflare.com/wp-content/uploads/2017/09/skyhigh.jpg" alt width="640" height="448" srcset="https://geekflare.com/wp-content/uploads/2017/09/skyhigh.jpg 640w, https://geekflare.com/wp-content/uploads/2017/09/skyhigh-377x264.jpg 377w" sizes="(max-width: 640px) 100vw, 640px" title="skyhigh"></p>
<p>Some of the essential <strong>features</strong> of Skyhigh are:</p>
<ul>
<li>Complete audit trail of users activity</li>
<li>Detect insider threats, compromised accounts</li>
<li>Compliance, user permission and security configuration auditing</li>
<li>Enforce data loss prevention policies</li>
<li>Cloud activity monitoring</li>
<li>IAM, account access, user behavior analytics</li>
<li>Integration with SIEM and IDM</li>
<li>Multi-tier remediation</li>
</ul>
<p>It supports a forensic investigation and automatically includes threats resolution data into self-learning for improved detection accuracy.</p>
<h2><span id="7-Qualys">7. Qualys</span></h2>
<p><a href="https://www.qualys.com/public-cloud/#aws" rel="nofollow noopener" target="_blank">Qualys</a>, one of the <strong>industry leaders</strong> in <a href="https://geekflare.com/online-scan-website-security-vulnerabilities/">vulnerability scanner platform for website</a>, network provide total visibility of AWS cloud to secure and compile from internal and external policies.</p>
<p>Qualys provides cloud agent which can be installed either on EC2 or at the source into AMI for automated asset discovery, classification, monitoring, and vulnerability remediation.</p>
<h2><span id="8-Scout2">8. Scout2</span></h2>
<p><a href="https://github.com/nccgroup/Scout2" rel="nofollow noopener" target="_blank">Scount2</a> is a python based <strong>open-source tool</strong> to view the security posture of AWS environment. Scout2 python script fetches CloudTrail, S3, AMI, EC2, etc. data and reports it in HTML format.</p>
<p><img class="alignnone size-full wp-image-18881" src="https://geekflare.com/wp-content/uploads/2017/10/scout2.png" alt width="604" height="459" srcset="https://geekflare.com/wp-content/uploads/2017/10/scout2.png 604w, https://geekflare.com/wp-content/uploads/2017/10/scout2-347x264.png 347w" sizes="(max-width: 604px) 100vw, 604px" title="scout2"></p>
<p>Risk items are categorized automatically and denoted in danger and warning with red and yellow color respectively.</p>
<p>Scout2 is actively maintained so if you are looking for a <strong>free solution</strong> then give a try to see if this serve the purpose.</p>
<h2><span id="9-Alert-Logic">9. Alert Logic</span></h2>
<p>Improve your AWS security posture with <a href="https://www.alertlogic.com/solutions/vulnerability-management-for-aws/" rel="nofollow noopener" target="_blank">Alert Logic Cloud Insight</a>. Alert Logic is capable of inspecting full stack infrastructure including network, open source, enterprise software against <strong>more than 92000 known vulnerabilities</strong>.</p>
<p><img class="alignnone size-full wp-image-18884" src="https://geekflare.com/wp-content/uploads/2017/10/alert-logic.png" alt width="622" height="313" srcset="https://geekflare.com/wp-content/uploads/2017/10/alert-logic.png 622w, https://geekflare.com/wp-content/uploads/2017/10/alert-logic-525x264.png 525w" sizes="(max-width: 622px) 100vw, 622px" title="alert logic"></p>
<p>Some of the essential Alert Logic key <strong>capabilities</strong> are:</p>
<ul>
<li>Visual topology map for faster prioritization</li>
<li>Remediation prioritization based on severity of vulnerabilities</li>
<li>Track improvement trends</li>
<li>Easy integration with SecOps &amp; DevOps using RESTful API</li>
<li>Agentless comprehensive checks</li>
</ul>
<h2><span id="10-AWS-Trusted-Advisor">10. AWS Trusted Advisor</span></h2>
<p>The list won&#8217;t be complete without mentioning <a href="https://aws.amazon.com/premiumsupport/trustedadvisor/" rel="nofollow noopener" target="_blank">AWS Trusted Advisor</a>, a real-time guide to improve security, reduce cost by following AWS best practices.</p>
<p><img class="alignnone size-full wp-image-18886" src="https://geekflare.com/wp-content/uploads/2017/10/aws-trusted-advisor.png" alt width="800" height="334" srcset="https://geekflare.com/wp-content/uploads/2017/10/aws-trusted-advisor.png 800w, https://geekflare.com/wp-content/uploads/2017/10/aws-trusted-advisor-632x264.png 632w" sizes="(max-width: 800px) 100vw, 800px" title="aws trusted advisor"></p>
<h2><span id="11-Security-Monkey">11. Security Monkey</span></h2>
<p><a href="https://github.com/Netflix/security_monkey" rel="nofollow noopener" target="_blank">Security Monkey</a> by Netflix is known to work on Ubuntu, Linux &amp; OS X. Get alerted when insecure configuration found in your AWS accounts.</p>
<p><img class="alignnone size-full wp-image-18887" src="https://geekflare.com/wp-content/uploads/2017/10/netflix-security-monkey.png" alt width="429" height="309" srcset="https://geekflare.com/wp-content/uploads/2017/10/netflix-security-monkey.png 429w, https://geekflare.com/wp-content/uploads/2017/10/netflix-security-monkey-367x264.png 367w" sizes="(max-width: 429px) 100vw, 429px" title="netflix security monkey"></p>
<p>Security Monkey store previous state of the environment and show you what and when got changed for auditing.</p>
<p>AWS provide security on core infrastructure but what you deploy, configure is <strong>your responsibility</strong>. I hope above listed AWS security scanning solution help you to <strong>keep your AWS cloud environment secure &amp; cost effective</strong>.</p>
<div class="essb_links essb_displayed_bottom essb_share essb_template_round-retina essb_template_modern-light-retina essb_1311933415 print-no" id="essb_displayed_bottom_1311933415" data-essb-postid="18703" data-essb-position="bottom" data-essb-button-style="icon" data-essb-template="round-retina essb_template_modern-light-retina" data-essb-counter-pos="hidden" data-essb-url="https://geekflare.com/aws-vulnerability-scanner/" data-essb-twitter-url="https://geekflare.com/aws-vulnerability-scanner/" data-essb-instance="1311933415"><ul class="essb_links_list essb_force_hide_name essb_force_hide"><li class="essb_item essb_link_twitter nolightbox"> <a href="#" title="" onclick="if (!window.__cfRLUnblockHandlers) return false; essb.window(&#39;https://twitter.com/intent/tweet?text=How+to+Perform+AWS+Security+Scanning+and+Configuration+Monitoring%3F&amp;url=https://geekflare.com/aws-vulnerability-scanner/&amp;counturl=https://geekflare.com/aws-vulnerability-scanner/&#39;,&#39;twitter&#39;,&#39;1311933415&#39;); return false;" target="_blank" rel="nofollow" class="nolightbox" data-cf-modified-a7f7c25a0c6fc357cacf1676-=""><span class="essb_icon essb_icon_twitter"></span><span class="essb_network_name essb_noname"></span></a></li><li class="essb_item essb_link_facebook nolightbox"> <a href="https://www.facebook.com/sharer/sharer.php?u=https://geekflare.com/aws-vulnerability-scanner/&t=How+to+Perform+AWS+Security+Scanning+and+Configuration+Monitoring%3F" title="" onclick="if (!window.__cfRLUnblockHandlers) return false; essb.window(&#39;https://www.facebook.com/sharer/sharer.php?u=https://geekflare.com/aws-vulnerability-scanner/&t=How+to+Perform+AWS+Security+Scanning+and+Configuration+Monitoring%3F&#39;,&#39;facebook&#39;,&#39;1311933415&#39;); return false;" target="_blank" rel="nofollow" class="nolightbox" data-cf-modified-a7f7c25a0c6fc357cacf1676-=""><span class="essb_icon essb_icon_facebook"></span><span class="essb_network_name essb_noname"></span></a></li><li class="essb_item essb_link_linkedin nolightbox"> <a href="https://www.linkedin.com/shareArticle?mini=true&amp;ro=true&amp;trk=EasySocialShareButtons&amp;title=How+to+Perform+AWS+Security+Scanning+and+Configuration+Monitoring%3F&amp;url=https://geekflare.com/aws-vulnerability-scanner/" title="" onclick="if (!window.__cfRLUnblockHandlers) return false; essb.window(&#39;https://www.linkedin.com/shareArticle?mini=true&amp;ro=true&amp;trk=EasySocialShareButtons&amp;title=How+to+Perform+AWS+Security+Scanning+and+Configuration+Monitoring%3F&amp;url=https://geekflare.com/aws-vulnerability-scanner/&#39;,&#39;linkedin&#39;,&#39;1311933415&#39;); return false;" target="_blank" rel="nofollow" class="nolightbox" data-cf-modified-a7f7c25a0c6fc357cacf1676-=""><span class="essb_icon essb_icon_linkedin"></span><span class="essb_network_name essb_noname"></span></a></li></ul></div><div class="essb_break_scroll"></div></div><p class="entry-meta"> <span class="entry-tags">Tags: <a href="https://geekflare.com/tag/aws/" rel="tag">AWS</a></span></p><div class="related-posts"><h3 class="related-title">More Great Reading on Geekflare</h3><ul class="related-list"><li><a href="https://geekflare.com/website-defacement-monitoring/" rel="bookmark" title="Permanent Link to11 Website Defacement Monitoring Tools for Better Security">11 Website Defacement Monitoring Tools for Better Security</a></li><li><a href="https://geekflare.com/cryptocurrency-and-cyber-security/" rel="bookmark" title="Permanent Link toCryptocurrency And Cyber Security &#8211; Are they Frenemies?">Cryptocurrency And Cyber Security &#8211; Are they Frenemies?</a></li><li><a href="https://geekflare.com/sql-injection-prevention-php/" rel="bookmark" title="Permanent Link toWhat is SQL Injection and How to Prevent in PHP Applications?">What is SQL Injection and How to Prevent in PHP Applications?</a></li><li><a href="https://geekflare.com/serverless-monitoring-troubleshooting-tools/" rel="bookmark" title="Permanent Link to8 Best Tools to Monitor and Debug Serverless Applications">8 Best Tools to Monitor and Debug Serverless Applications</a></li><li><a href="https://geekflare.com/joomla-security-vulnerability-scanner/" rel="bookmark" title="Permanent Link toJoomla Security Scanner to Keep Website Safe and Secure">Joomla Security Scanner to Keep Website Safe and Secure</a></li><li><a href="https://geekflare.com/secure-mime-types-in-apache-nginx-with-x-content-type-options/" rel="bookmark" title="Permanent Link toSecure MIME Types in Apache &#038; Nginx with X-Content-Type-Options">Secure MIME Types in Apache &#038; Nginx with X-Content-Type-Options</a></li></ul></div><footer class="entry-footer"></footer></article><div class="after-entry widget-area"><section id="elementor-library-5" class="widget widget_elementor-library"><div class="widget-wrap"> <div data-elementor-type="section" data-elementor-id="30355" class="elementor elementor-30355" data-elementor-settings="[]">
<div class="elementor-inner">
<div class="elementor-section-wrap">
<section class="elementor-element elementor-element-6a53e19f elementor-section-stretched elementor-section-boxed elementor-section-height-default elementor-section-height-default elementor-section elementor-top-section" data-id="6a53e19f" data-element_type="section" data-settings="{&quot;background_background&quot;:&quot;classic&quot;,&quot;stretch_section&quot;:&quot;section-stretched&quot;}">
<div class="elementor-container elementor-column-gap-default">
<div class="elementor-row">
<div class="elementor-element elementor-element-66ff66f7 elementor-column elementor-col-100 elementor-top-column" data-id="66ff66f7" data-element_type="column">
<div class="elementor-column-wrap  elementor-element-populated">
<div class="elementor-widget-wrap">
<div class="elementor-element elementor-element-870bfc8 elementor-widget elementor-widget-uael-fancy-heading" data-id="870bfc8" data-element_type="widget" data-widget_type="uael-fancy-heading.default">
<div class="elementor-widget-container">
<div class="uael-module-content uael-fancy-text-node" data-animation="slide" data-speed="500" data-pause="2000" data-mousepause="1" data-strings="[&quot;Fast?&quot;,&quot;Slow?&quot;,&quot;Secure?&quot;,&quot;Mobile-ready?&quot;,&quot;SEO-ready?&quot;,&quot;Following Best-practices?&quot;,&quot;Optimized for Performance?&quot;]">
<h3 class="uael-fancy-text-wrap uael-fancy-text-slide">
<span class="uael-fancy-heading uael-fancy-text-prefix">Is Your Website</span>
<span class="uael-fancy-stack">
<span class="uael-fancy-heading uael-fancy-text-main uael-slide-main uael-adjust-width">
<span class="uael-slide-main_ul">
<span class="uael-slide-block"><span class="uael-slide_text">Fast?</span>
</span>
<span class="uael-slide-block"><span class="uael-slide_text">Slow?</span>
</span>
<span class="uael-slide-block"><span class="uael-slide_text">Secure?</span>
</span>
<span class="uael-slide-block"><span class="uael-slide_text">Mobile-ready?</span>
</span>
<span class="uael-slide-block"><span class="uael-slide_text">SEO-ready?</span>
</span>
<span class="uael-slide-block"><span class="uael-slide_text">Following Best-practices?</span>
</span>
<span class="uael-slide-block"><span class="uael-slide_text">Optimized for Performance?</span>
</span>
</span>
</span>
</span>
</h3> </div>
</div>
</div>
<div class="elementor-element elementor-element-850ac34 elementor-widget elementor-widget-text-editor" data-id="850ac34" data-element_type="widget" data-widget_type="text-editor.default">
<div class="elementor-widget-container">
<div class="elementor-text-editor elementor-clearfix"><p>Modern tool for modern site. </p><p>Geekflare Audit tool let you quickly find out how does your site perform against <b>best practices</b>, <b>performance</b> and <b>SEO</b>. With the responsive and detailed request waterfall, you can inspect how does your webpage load and improve. </p></div>
</div>
</div>
<div class="elementor-element elementor-element-c8b5e88 elementor-widget elementor-widget-shortcode" data-id="c8b5e88" data-element_type="widget" data-widget_type="shortcode.default">
<div class="elementor-widget-container">
<div class="elementor-shortcode">
<form class="geekflare-tools-list test-form" onsubmit="if (!window.__cfRLUnblockHandlers) return false; return false" data-cf-modified-a7f7c25a0c6fc357cacf1676-="">
<div class="form-input" data-field="url_host_ip">
<input class="form-field js-field-url-host-ip" placeholder="www.example.com" type="text">
</div>
<div class="d-none js-selected-tool">
<div class="js-tool">
<span data-url="https://gf.dev/website-audit"></span>
</div>
</div>
<button class="form-submit button button-primary button-solid" type="submit">
<span class="icon icon-run">Run Test</span>
</button>
</form>
</div>
</div>
</div>
</div>
</div>
</div>
</div>
</div>
</section>
</div>
</div>
</div>
</div></section>
</div></main></div></div><div id="footer" class="footer-widgets"><h2 class="genesis-sidebar-title screen-reader-text">Footer</h2><div class="flexible-widgets widget-area widget-odd"><div class="wrap"><section id="elementor-library-2" class="widget widget_elementor-library"><div class="widget-wrap"> <div data-elementor-type="section" data-elementor-id="29156" class="elementor elementor-29156" data-elementor-settings="[]">
<div class="elementor-inner">
<div class="elementor-section-wrap">
<section class="elementor-element elementor-element-2d5501e8 elementor-section-content-middle elementor-section-stretched elementor-section-boxed elementor-section-height-default elementor-section-height-default elementor-section elementor-top-section" data-id="2d5501e8" data-element_type="section" data-settings="{&quot;stretch_section&quot;:&quot;section-stretched&quot;}">
<div class="elementor-container elementor-column-gap-no">
<div class="elementor-row">
<div class="elementor-element elementor-element-6d87cf2b elementor-column elementor-col-100 elementor-top-column" data-id="6d87cf2b" data-element_type="column">
<div class="elementor-column-wrap  elementor-element-populated">
<div class="elementor-widget-wrap">
<div class="elementor-element elementor-element-2bb55d7f elementor-widget elementor-widget-heading" data-id="2bb55d7f" data-element_type="widget" data-widget_type="heading.default">
<div class="elementor-widget-container">
<h2 class="elementor-heading-title elementor-size-default">Power Your Business</h2> </div>
</div>
<div class="elementor-element elementor-element-275820f elementor-widget elementor-widget-text-editor" data-id="275820f" data-element_type="widget" data-widget_type="text-editor.default">
<div class="elementor-widget-container">
<div class="elementor-text-editor elementor-clearfix"><p style="text-align: center;">Choosing the right product and service is essential to run an online business. Here are some of the tools and services to help your business grow.</p></div>
</div>
</div>
<section class="elementor-element elementor-element-27c18a85 elementor-section-boxed elementor-section-height-default elementor-section-height-default elementor-section elementor-inner-section" data-id="27c18a85" data-element_type="section">
<div class="elementor-container elementor-column-gap-wider">
<div class="elementor-row">
<div class="elementor-element elementor-element-721e4df0 elementor-column elementor-col-33 elementor-inner-column" data-id="721e4df0" data-element_type="column">
<div class="elementor-column-wrap  elementor-element-populated">
<div class="elementor-widget-wrap">
<div class="elementor-element elementor-element-8b92e1d elementor-position-top elementor-vertical-align-top elementor-widget elementor-widget-image-box" data-id="8b92e1d" data-element_type="widget" data-widget_type="image-box.default">
<div class="elementor-widget-container">
<div class="elementor-image-box-wrapper"><figure class="elementor-image-box-img"><img width="230" height="228" src="https://geekflare.com/wp-content/uploads/2018/09/netsparker-logo.png" class="attachment-full size-full" alt="" /></figure><div class="elementor-image-box-content"><h3 class="elementor-image-box-title">Netsparker</h3><p class="elementor-image-box-description">Netsparker uses the Proof-Based Scanning™ to automatically verify the identified vulnerabilities with a proof of exploit, thus making it possible to scan thousands of web applications and generate actionable results within just hours.
<p>
<center><a href="https://www.netsparker.com/?utm_source=geekflare&amp;utm_medium=cpc&amp;utm_campaign=poweryourbusiness" target="_blank" class="button primary" draggable="false">Try Netsparker</a></center></p></div></div> </div>
</div>
</div>
</div>
</div>
<div class="elementor-element elementor-element-109e5d33 elementor-column elementor-col-33 elementor-inner-column" data-id="109e5d33" data-element_type="column">
<div class="elementor-column-wrap  elementor-element-populated">
<div class="elementor-widget-wrap">
<div class="elementor-element elementor-element-b4d7eb2 elementor-position-top elementor-vertical-align-top elementor-widget elementor-widget-image-box" data-id="b4d7eb2" data-element_type="widget" data-widget_type="image-box.default">
<div class="elementor-widget-container">
<div class="elementor-image-box-wrapper"><figure class="elementor-image-box-img"><img width="801" height="600" src="https://geekflare.com/wp-content/uploads/2019/02/kinsta-logo2.png" class="attachment-full size-full" alt="" srcset="https://geekflare.com/wp-content/uploads/2019/02/kinsta-logo2.png 801w, https://geekflare.com/wp-content/uploads/2019/02/kinsta-logo2-360x270.png 360w" sizes="(max-width: 801px) 100vw, 801px" /></figure><div class="elementor-image-box-content"><h3 class="elementor-image-box-title">Kinsta</h3><p class="elementor-image-box-description">Probably the best managed WordPress cloud platform to host small to enterprise sites. Kinsta leverage Google's low latency network infrastructure to deliver content faster.
<br>Free SSL, CDN, backup and a lot more with outstanding support.
<b>You'll love it</b>.
<p>
</p><center><a href="https://kinsta.com?kaid=FYDUAKAIRLKF" target="_blank" class="button primary" draggable="false">Try Kinsta</a></center></p></div></div> </div>
</div>
</div>
</div>
</div>
<div class="elementor-element elementor-element-4dca56c1 elementor-column elementor-col-33 elementor-inner-column" data-id="4dca56c1" data-element_type="column">
<div class="elementor-column-wrap  elementor-element-populated">
<div class="elementor-widget-wrap">
<div class="elementor-element elementor-element-b5ad049 elementor-position-top elementor-vertical-align-top elementor-widget elementor-widget-image-box" data-id="b5ad049" data-element_type="widget" data-widget_type="image-box.default">
<div class="elementor-widget-container">
<div class="elementor-image-box-wrapper"><figure class="elementor-image-box-img"><img width="326" height="124" src="https://geekflare.com/wp-content/uploads/2019/08/sucuri-logo-retina.png" class="attachment-full size-full" alt="" /></figure><div class="elementor-image-box-content"><h3 class="elementor-image-box-title">SUCURI</h3><p class="elementor-image-box-description">A global CDN and cloud-based security for your website to supercharge the performance and secure from online threats.
SUCURI WAF protect from OWASP top 10 vulnerabilities, brute force, DDoS, malware and more.<br>
Make your site load faster by up to <b>70%</b>.
<p>
</p><center><a href="https://sucuri.7eer.net/9BJLe" target="_blank" class="button primary" draggable="false">Try SUCURI</a></center></p></div></div> </div>
</div>
</div>
</div>
</div>
</div>
</div>
</section>
<div class="elementor-element elementor-element-554bf11 elementor-widget elementor-widget-html" data-id="554bf11" data-element_type="widget" data-widget_type="html.default">
<div class="elementor-widget-container">
<center><a href="https://geekflare.com/resources/" class="button" draggable="false">+ 10 More Awesome Resources</a></center> </div>
</div>
</div>
</div>
</div>
</div>
</div>
</section>
</div>
</div>
</div>
</div></section>
</div></div></div><footer class="site-footer"><div class="wrap"><nav class="nav-secondary" aria-label="Secondary"><div class="wrap"><ul id="menu-footer-right" class="menu genesis-nav-menu menu-secondary js-superfish"><li id="menu-item-28206" class="menu-item menu-item-type-post_type menu-item-object-page menu-item-28206"><a href="https://geekflare.com/about/"><span>About</span></a></li>
<li id="menu-item-22955" class="menu-item menu-item-type-post_type menu-item-object-page menu-item-22955"><a href="https://geekflare.com/contact/"><span>Contact</span></a></li>
<li id="menu-item-22053" class="menu-item menu-item-type-custom menu-item-object-custom menu-item-22053"><a href="https://geekflare.com/sitemap_index.xml"><span>Sitemap</span></a></li>
<li id="menu-item-22051" class="menu-item menu-item-type-post_type menu-item-object-page menu-item-22051"><a href="https://geekflare.com/terms/"><span>Terms</span></a></li>
<li id="menu-item-22052" class="menu-item menu-item-type-post_type menu-item-object-page menu-item-privacy-policy menu-item-22052"><a href="https://geekflare.com/privacy/"><span>Privacy</span></a></li>
<li id="menu-item-22055" class="menu-item menu-item-type-post_type menu-item-object-page menu-item-22055"><a href="https://geekflare.com/disclosure/"><span>Disclosure</span></a></li>
<li id="menu-item-26099" class="menu-item menu-item-type-post_type menu-item-object-page menu-item-26099"><a href="https://geekflare.com/contribute/"><span>Write for Us</span></a></li>
</ul></div></nav><p>&#x000A9;&nbsp;2020 · Geekflare </p></div></footer></div><script data-cfasync="false" async type="text/javascript" src="https://d31vxm9ubutrmw.cloudfront.net/static/js/813.js"></script> <script type="a7f7c25a0c6fc357cacf1676-text/javascript">
		// Hide Header on Scroll Down but Show when Scroll Up
		var didScroll;
		var lastScrollTop = 0;
		var delta = 5;
		var navbarHeight = '';

		jQuery(window).load( function() {
			navbarHeight = jQuery('header.site-header').outerHeight();
			jQuery('body').css('paddingTop',navbarHeight);
		});

		jQuery(window).scroll(function(event){
			didScroll = true;
		});

		setInterval(function() {
			if (didScroll) {
				geekflare_hasScrolled();
				didScroll = false;
			}
		}, 250);

		function geekflare_hasScrolled()
		{
			var st = jQuery(this).scrollTop();

			// Make sure to scroll more than delta
			if(Math.abs(lastScrollTop - st) <= delta)
				return;

			// If scrolled down and are past the navbar
			// This is necessary so you never see what is "behind" the navbar.
			if (st > lastScrollTop && st > navbarHeight){
				// Scroll Down
				jQuery('header.site-header').css('top',-navbarHeight).removeClass('shadow');
			} else {
				// Scroll Up
				if(st + jQuery(window).height() < jQuery(document).height()) {
					jQuery('header.site-header').css('top',0).addClass('shadow');
				}
			}

			if (st < 15){
				jQuery('header.site-header').css('top',0).removeClass('shadow');
			}

			lastScrollTop = st;
		}
	</script>
<link rel='stylesheet' id='elementor-frontend-css' href='https://geekflare.com/wp-content/plugins/elementor/assets/css/frontend.min.css' type='text/css' media='all' />
<link rel='stylesheet' id='elementor-post-30355-css' href='https://geekflare.com/wp-content/uploads/elementor/css/post-30355.css' type='text/css' media='all' />
<link rel='stylesheet' id='elementor-post-29156-css' href='https://geekflare.com/wp-content/uploads/elementor/css/post-29156.css' type='text/css' media='all' />
<link rel='stylesheet' id='elementor-icons-css' href='https://geekflare.com/wp-content/plugins/elementor/assets/lib/eicons/css/elementor-icons.min.css' type='text/css' media='all' />
<link rel='stylesheet' id='elementor-animations-css' href='https://geekflare.com/wp-content/plugins/elementor/assets/lib/animations/animations.min.css' type='text/css' media='all' />
<link rel='stylesheet' id='elementor-pro-css' href='https://geekflare.com/wp-content/plugins/elementor-pro/assets/css/frontend.min.css' type='text/css' media='all' />
<link rel='stylesheet' id='uael-frontend-css' href='https://geekflare.com/wp-content/plugins/ultimate-elementor/assets/min-css/uael-frontend.min.css' type='text/css' media='all' />
<link rel='stylesheet' id='elementor-global-css' href='https://geekflare.com/wp-content/uploads/elementor/css/global.css' type='text/css' media='all' />
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/table-of-contents-plus/front.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-includes/js/comment-reply.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-includes/js/hoverIntent.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/themes/genesis/lib/js/menu/superfish.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/themes/genesis/lib/js/menu/superfish.args.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/themes/genesis/lib/js/skip-links.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/themes/authority-pro/js/custom.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript">
/* <![CDATA[ */
var genesis_responsive_menu = {"mainMenu":"Menu","menuIconClass":"dashicons-before dashicons-menu","subMenu":"Submenu","subMenuIconClass":"dashicons-before dashicons-arrow-down-alt2","menuClasses":{"combine":[".nav-primary",".nav-social"],"others":[]}};
var genesis_responsive_menu = {"mainMenu":"Menu","menuIconClass":"dashicons-before dashicons-menu","subMenu":"Submenu","subMenuIconClass":"dashicons-before dashicons-arrow-down-alt2","menuClasses":{"combine":[".nav-primary",".nav-social"],"others":[]}};
/* ]]> */
</script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/themes/authority-pro/js/responsive-menus.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/ank-prism-for-wp/out/prism-js.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript">
/* <![CDATA[ */
var megamenu = {"timeout":"300","interval":"100"};
var megamenu = {"timeout":"300","interval":"100"};
/* ]]> */
</script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/megamenu/js/maxmegamenu.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/megamenu-pro/assets/public.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-includes/js/wp-embed.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/ultimate-elementor/assets/min-js/uael-frontend.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/ultimate-elementor/assets/min-js/typed.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/ultimate-elementor/assets/min-js/rvticker.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/elementor/assets/js/frontend-modules.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/elementor-pro/assets/lib/sticky/jquery.sticky.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript">
var ElementorProFrontendConfig = {"ajaxurl":"https:\/\/geekflare.com\/wp-admin\/admin-ajax.php","nonce":"0a1f1f0a10","shareButtonsNetworks":{"facebook":{"title":"Facebook","has_counter":true},"twitter":{"title":"Twitter"},"google":{"title":"Google+","has_counter":true},"linkedin":{"title":"LinkedIn","has_counter":true},"pinterest":{"title":"Pinterest","has_counter":true},"reddit":{"title":"Reddit","has_counter":true},"vk":{"title":"VK","has_counter":true},"odnoklassniki":{"title":"OK","has_counter":true},"tumblr":{"title":"Tumblr"},"delicious":{"title":"Delicious"},"digg":{"title":"Digg"},"skype":{"title":"Skype"},"stumbleupon":{"title":"StumbleUpon","has_counter":true},"telegram":{"title":"Telegram"},"pocket":{"title":"Pocket","has_counter":true},"xing":{"title":"XING","has_counter":true},"whatsapp":{"title":"WhatsApp"},"email":{"title":"Email"},"print":{"title":"Print"}},"facebook_sdk":{"lang":"en_US","app_id":""}};
</script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/elementor-pro/assets/js/frontend.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-includes/js/jquery/ui/position.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/elementor/assets/lib/dialog/dialog.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/elementor/assets/lib/waypoints/waypoints.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/elementor/assets/lib/swiper/swiper.min.js'></script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript">
var elementorFrontendConfig = {"environmentMode":{"edit":false,"wpPreview":false},"is_rtl":false,"breakpoints":{"xs":0,"sm":480,"md":768,"lg":1025,"xl":1440,"xxl":1600},"version":"2.8.5","urls":{"assets":"https:\/\/geekflare.com\/wp-content\/plugins\/elementor\/assets\/"},"settings":{"page":[],"general":{"elementor_global_image_lightbox":"yes"},"editorPreferences":[]},"post":{"id":18703,"title":"How to Perform AWS Security Scanning and Configuration Monitoring?","excerpt":""}};
</script>
<script type="a7f7c25a0c6fc357cacf1676-text/javascript" src='https://geekflare.com/wp-content/plugins/elementor/assets/js/frontend.min.js'></script>
<link rel="stylesheet" id="essb-cct-style" href="https://geekflare.com/wp-content/plugins/easy-social-share-buttons3/lib/modules/click-to-tweet/assets/css/styles.min.css" type="text/css" media="all" /><script type="a7f7c25a0c6fc357cacf1676-text/javascript">
				(function() {
				var po = document.createElement('script'); po.type = 'text/javascript'; po.async=true;;
				po.src = 'https://geekflare.com/wp-content/plugins/easy-social-share-buttons3/assets/js/essb-core.min.js';
				var s = document.getElementsByTagName('script')[0]; s.parentNode.insertBefore(po, s);
		})();</script><script type="a7f7c25a0c6fc357cacf1676-text/javascript"></script><script src="https://ajax.cloudflare.com/cdn-cgi/scripts/7089c43e/cloudflare-static/rocket-loader.min.js" data-cf-settings="a7f7c25a0c6fc357cacf1676-|49" defer=""></script></body></html>
