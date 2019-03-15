<?php
remove_action( 'genesis_footer', 'genesis_do_footer' );
add_action( 'genesis_footer', 'wps_do_footer' );
function wps_do_footer() {
    genesis_widget_area ( 'footer-left' ); 
    $creds_text     = sprintf( '[footer_copyright before="%s "] &#x000B7; [footer_childtheme_link before="" after=" %s"] [footer_genesis_link url="http://www.studiopress.com/" before=""] &#x000B7; [footer_wordpress_link] &#x000B7; [footer_loginout]', __( 'Copyright', 'genesis' ), __( 'on', 'genesis' ) );
    $creds     = $creds_text ? sprintf( '<div class="creds"><p>%s</p></div>', $creds_text ) : ''; 
    echo apply_filters( 'the_content', $creds ); 
}