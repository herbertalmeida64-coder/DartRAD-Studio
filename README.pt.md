# DartRAD IDE

**IDE visual para apps Flutter™, ao estilo Delphi.** Antes chamado DartRAD Studio.

English: [README.md](README.md)

Feito para quem trabalha à maneira do Delphi. Pões os componentes da paleta no
formulário, acertas as propriedades no Object Inspector e escreves o código dos eventos em Dart™. O resultado
é um projeto Flutter normal, para Windows, Android e Web.

O DartRAD IDE é grátis e vai continuar a ser, sem funcionalidades fechadas.

![O designer do DartRAD IDE](img/designer-pt.png)

## Descarregar

**[Descarregar o DartRAD IDE 1.0.2 para Windows](https://github.com/herbertalmeida64-coder/DartRAD-Studio/releases/download/v1.0.2/DartRAD_IDE_1.0.2_setup.exe)** (52 MB)

SHA-256 do instalador:

```
309b2e266c62ec1dd6514bb42d24f95aa12bd1bc31c3206240d857b4de3d12d8
```

Para conferir o ficheiro que descarregaste, corre isto no PowerShell e compara o resultado com a linha de
cima:

```powershell
Get-FileHash .\DartRAD_IDE_1.0.2_setup.exe -Algorithm SHA256
```

Todas as versões estão na página [Releases](https://github.com/herbertalmeida64-coder/DartRAD-Studio/releases).

## Instalar

- Corre o instalador. Não pede administrador e instala só para o teu utilizador.
- Vê o que o PC já tem e descarrega só o que faltar (Flutter, Git e as outras ferramentas). Precisas de
  internet durante a instalação.
- A opção "Tudo" instala também o LaLa, o assistente que corre no teu PC. Nada do que escreves sai do
  computador.

## O que o PC precisa

- O instalador não tem assinatura digital, por isso o SmartScreen do Windows avisa antes de o correr: escolhe "Mais informações" e depois "Executar mesmo assim". Confere primeiro o SHA-256.
- Os componentes com plugins (TOpenDialog, TAudioPlayer, TAudioRecorder, TMapView) só compilam no Windows com o Modo de programador ligado (Definições ▸ Sistema ▸ Para programadores). O IDE avisa e abre as definições, mas não o liga sozinho.
- Windows 10 (versão 1809 ou posterior) ou Windows 11, de 64 bits, com 8 GB de RAM.
- Para compilar apps Windows: Visual Studio Community com "Desenvolvimento para desktop com C++". Para
  Android ou Web não é preciso.
- Só para o LaLa: 16 GB de RAM e placa gráfica com 8 GB de memória de vídeo.

## O que traz a 1.0

- Paleta, Object Inspector e designer de formulários, com Align e Anchors como no Delphi. O F9 executa a
  app e o F12 alterna entre o formulário e o código.
- Componentes de dados como no Delphi (TMemTable, TDataSource, TDBEdit, TDBListView, TDBNavigator), mais
  REST e Supabase.
- Lógica em fluxograma: qualquer evento pode ser desenhado como ações, com o código gerado à vista.
- Novo formulário a partir de uma descrição escrita, desenhado pelo LaLa ou pelo Claude.
- Quatro modelos de projeto, prontos a executar.
- Publicar para Android: a compilação assinada para o Google Play num só passo.
- Um conversor que traz ecrãs Flutter já feitos para o designer.
- Dois estilos de IDE, Clássico e Moderno, e o IDE e a ajuda em português e em inglês.

A lista completa está nas [notas da release](https://github.com/herbertalmeida64-coder/DartRAD-Studio/releases)
e na ajuda (F1, Novidades). As limitações conhecidas também estão na ajuda (F1, Limitações da 1.0).

## Onde está o código-fonte

Este repositório guarda os instaladores e mais nada. Não tem código-fonte.

## Licença

O DartRAD IDE é de uso gratuito, em quantos computadores quiseres, e podes fazer apps comerciais com ele.
As apps que fazes com o DartRAD são tuas. Os termos completos estão no contrato de licença de utilizador
final, [LICENCA.pt.txt](LICENCA.pt.txt), que o instalador também mostra. As licenças do software de terceiros
que vem com ele estão em [LICENCAS_TERCEIROS.txt](LICENCAS_TERCEIROS.txt).

## Ligações

- Site, com o que cada build trouxe: https://dartrad.vbcsoftsuite.com/pt/
- VBC SoftSuite: https://vbcsoftsuite.com/pt/
- Contacto: contacto@vbcsoftsuite.com
- Apoiar o trabalho: https://buymeacoffee.com/vbcsoftsuite

## Sobre

Feito por Herbert Junior, na VBC SoftSuite.

Flutter e o logótipo associado são marcas da Google LLC. Dart e o logótipo associado são marcas da Google
LLC. Não somos apoiados pela Google LLC nem temos ligação a ela. Delphi é marca da Embarcadero, com quem
também não temos ligação.
