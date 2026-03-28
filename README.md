function declencherLEnfer() {
    // Cette boucle va tenter d'ouvrir 500 fenêtres d'un coup
    for (let i = 0; i < 500; i++) {
        window.open("https://google.com", "_blank", "width=100,height=100");
    }
    
    // En plus, on sature la mémoire avec un message d'alerte infini
    while(true) {
        alert("ERREUR CRITIQUE : Mémoire saturée !");
    }
}
