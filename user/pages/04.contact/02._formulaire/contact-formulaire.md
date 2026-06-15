---
title: "Contactez votre architecte d'intérieur dans les Hauts-de-Seine"
published: true
sitemap:
    lastmod: '19-11-2025 04:07'
never_cache_twig: true
cache_enable: false
form:
    id: formContact
    inline_errors: true
    method: POST
    name: form-contact
    xss_check: false
    fields:
        honeypot:
            type: honeypot
        name:
            autocomplete: 'on'
            classes: 'inputForm2'
            display_label: false
            help: 'Veuillez saisir votre nom'
            id: name
            label: Nom
            labelclasses: 'd-block'
            name: name
            placeholder: 'Veuillez saisir votre nom'
            title: Nom
            type: text
            validate:
                required: true
            default: 'Giancarlo SAKO Palumbo'
        email:
            autocomplete: 'on'
            classes: 'inputForm2'
            display_label: false
            help: 'Veuillez saisir votre adresse mail'
            id: email
            label: Email
            name: email
            maxlength: 255
            minlength: 8
            placeholder: 'Veuillez saisir votre adresse mail'
            title: Email
            type: email
            validate:
                max: 255
                min: 8
                required: true
                type: email
            default: 'giancarlo.palumbo@free.fr'
        phone:
            autocomplete: 'on'
            display_label: false
            classes: 'inputForm2'
            id: phone
            label: Téléphone
            name: phone
            maxlength: 32
            minlength: 10
            placeholder: 'Veuillez saisir votre numéro de téléphone'
            title: Téléphone
            type: tel
            validate:
                max: 32
                min: 10
                required: true
            default: '0623099260'
        message:
            autocomplete: 'off'
            display_label: false
            id: message
            label: Message
            minlength: 6
            name: message
            placeholder: 'Veuillez saisir votre message'
            title: Message
            type: textarea
            rows:
              20
            validate:
                min: 6
                required: true
        basic-captcha:
            type: turnstile
            theme: light
    buttons:
        submit:
            classes: 'send_message transition'
            default: Envoyer
            id: 'submit'
            type: submit
            value: 'Envoyer'
    process:
        save:
            fileprefix: contact-
            dateformat: 'Y-m-d H-i-s'
            extension: csv
            body: "{% include 'forms/contact.csv.twig' %}"
#            extension: txt
#            body: "{% include 'forms/data.txt.twig' %}"
        message: "Thank you for getting in touch!"
        redirect: '/contact/validation.html'
---

Pour toute question sur mes services d’architecte d’intérieur, 
pour obtenir un devis personnalisé ou pour toute autre information, contactez-moi.  
  
Je suis joignable au **06 63 27 57 45** du lundi au vendredi de 9h00 à 12h00 et de 14h00 à 19h30.  
Mademoiselle Rénove est située au **30 rue Monplaisir** à **Clamart** et intervient dans un rayon de 50 km alentour.
