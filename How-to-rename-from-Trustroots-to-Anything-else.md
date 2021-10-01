Welcome to the fedi-trustroots wiki!

Favicon:
see placeholder.png

TODO: This needs to be understood, we have different icons for Firefox than for Chromium - for Chromium it was in the public/img/icons/android directory and for Firefox somewhere else, also there are icons for unread messages that also need to be generated (we might not need this if we do not support messaging)

Image on main page:
see public\img\logo\Placeholder_view_vector.svg

For the name itself:
Change the value of brandName in modules\core\client\utils\constants.js and of app: {title and description also change FEDERATED_PLATFORM_NAME in the email template trustroots\modules\core\server\views\email-templates\email.server.view.html

TODO: we should add the brandName to use the same config as app.title or local.title - need to understand how that works first. e.g. not compiling in NavigationLoggedOut but yes in Home.component.js somehow using this C:\Users\cfriedlander\Desktop\temp\trustroots\modules\core\client\services\settings.client.service.js

