function doGet() {
  return HtmlService.createHtmlOutputFromFile('Index')
    .setTitle('Vale Encantado - Etiquetas Escolares')
    .addMetaTag('viewport', 'width=device-width, initial-scale=1');
}
