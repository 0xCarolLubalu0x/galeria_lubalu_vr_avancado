# RELATÓRIO TÉCNICO
# PROJETO VR NO METAVERSO
**Web 3.0 | Residência em TIC 29 - Atividade Avaliativa**

## SEÇÃO 1 - IDENTIFICAÇÃO
* **Nome Completo:** Caroline Rodrigues da Silva e Lopes
* **Turma / Residência:** Turma 7 | Trilha 2 | Web 3.0 | Residência TIC 29
* **Limitação de Hardware Relatada:** Utilização de sistema operacional macOS, o que inviabiliza testes. 

## SEÇÃO 2 - CONCEITO DO PROJETO
* **2.1 Nome do Projeto:** Galeria Lubalu VR
* **2.2 Contexto e Objetivo no Metaverso:** Criar uma galeria de arte virtual imersiva que ilustra a trajetória pessoal com a intersecção entre arte, agroecologia e tecnologia Web3. O objetivo é oferecer um espaço contemplativo onde o usuário possa interagir com obras e mídias.
* **2.3 Descrição Geral do Ambiente Virtual:** O ambiente é composto por duas salas interligadas divididas por um corredor central. A sala "Nutrição" foca em elementos orgânicos com plantas e texturas naturais e expoe o que nutre, enquanto a sala "Expansão" possui uma estética tecnológica, com telas e interações virtuais.

## SEÇÃO 3 - CONFIGURAÇÃO TÉCNICA DO PROJETO
* **3.1 Versão do Unity e Porquê:** Unity 6000.3.7f1 LTS, por ser a versão estável recomendada para integração com o Meta XR SDK.
* **3.2 Instalação do Meta XR SDK:** Acesso via Package Manager, importação do pacote oficial da Meta e adição do escopo OpenXR no Project Settings.
* **3.3 Configurações de Build para Android/Meta Quest:** Switch Platform configurado para Android, ajuste de compressão de textura e Minimum API Level ajustado para compatibilidade com a linha Quest.
* **3.4 Configuração do XR Plugin Management:** Opção OpenXR habilitada na aba Android para garantir a comunicação com o hardware.
* **3.5 Movimentação no PC (Editor):** O componente `XR Device Simulator` (incluindo Locomotion e Generate_Inputs) foi configurado na cena para cumprir a exigência estrutural. No entanto, devido a incompatibilidades de input no macOS, não foi possível emular os controles na prática.

## SEÇÃO 4 - ASSETS E ELEMENTOS DA CENA
**ASSET 1**
* **Nome:** Obras de Arte (Quadros)
* **Tipo:** Material / Textura (Sprite 2D)
* **Origem:** Arquivos autorais importados
* **Função:** Compor a curadoria visual e narrativa da galeria.

**ASSET 2**
* **Nome:** Paredes, Chão, Teto e Janelas
* **Tipo:** Objetos 3D e Plane (Primitivos Unity)
* **Origem:** Unity
* **Função:** Delimitar o espaço físico, criar recortes de luz e receber os componentes de colisão (Mesh/Box Collider).

**ASSET 3**
* **Nome:** Elementos Decorativos e Interativos (Laptop_white_off, telao_video, espada_s_jorge)
* **Tipo:** Objetos 3D
* **Origem:** Assets importados
* **Função:** Ambientação espacial e pontos de ancoragem para os scripts de interação XR e reprodução de mídia.

## SEÇÃO 5 - HIERARQUIA DE GAME OBJECTS
**Scene:** Galeria_Principal

A organização foi baseada no agrupamento lógico:
* **[--- MANAGEMENT & XR ---]**
    * XR Interaction Manager
    * Locomotion
    * Generate_Inputs
* **[--- ENVIRONMENT ---]**
    * iluminacao1 / iluminacao2 / iluminacao3
    * chao
    * janela2
    * _sala_nutricao (Contendo todos os objetos Quadro)
    * espada_s_jorge (1 e 2)
* **[--- INTERACTABLES ---]**
    * Laptop_white_off
    * telao_video

## SEÇÃO 6 - SISTEMA DE INTERAÇÃO
**6.1 Descrição da Interação Principal:** O projeto possui duas interações em C# via XR Simple Interactable. A primeira ocorre no `Laptop_white_off` para ativar um painel holográfico. A segunda ocorre no `telao_video` para dar play/pause em uma mídia utilizando o componente VideoPlayer.

**6.2 Script C# - HologramaInterativo.cs:**
```csharp
using UnityEngine;

public class HologramaInterativo : MonoBehaviour
{
    // a tela do holograma (a que salta)
    public GameObject telaHolograma;

    // Função que será chamada quando o jogador apontar/passar o mouse no laptop
    public void LigarHolograma()
    {
        // Ativa o objeto da tela, fazendo ele aparecer na cena
        telaHolograma.SetActive(true);
    }

    // Função que será chamada quando o jogador tirar o apontador/mouse do laptop
    public void DesligarHolograma()
    {
        // Desativa o objeto da tela, fazendo ele sumir da cena
        telaHolograma.SetActive(false);
    }
}
```

**6.3 Script C# - ControleDeVideo.cs:**
```csharp
using UnityEngine;
using UnityEngine.Video; 

public class ControleDeVideo : MonoBehaviour
{
    public VideoPlayer meuVideo;

    public void TocarVideo()
    {
        meuVideo.Play(); // Dá o play no vídeo
    }

    public void PausarVideo()
    {
        meuVideo.Pause(); // Pausa o vídeo
    }
}
```

## SEÇÃO 7 - PLANEJAMENTO DO REPOSITÓRIO GITHUB
**7.1 Nome do Repositório:** GaleriaLubalu_VR

**7.2 Estrutura de Pastas:**

/Assets: Organizado em subpastas específicas criadas para o projeto (_Cenas, _Materiais, _Modelos, _prefabs, _texturas, _videos).

/ProjectSettings: Configurações do projeto e de Build.

.gitignore: Configurado na raiz para bloquear pastas locais pesadas.

## SEÇÃO 8 - PLANO DE EXECUÇÃO PASSO A PASSO
**Etapa 1:** Estruturação do repositório remoto e pastas base (_Cenas, _Materiais, etc.).

**Etapa 2:** Instalação do Unity 6 e importação do Meta XR SDK.

**Etapa 3:** Modelagem com objetos primitivos e aplicação de materiais customizados (paredes, cimento, vidro).

**Etapa 4:** Configuração de iluminação cênica (iluminacao1, 2 e 3).

**Etapa 5:** Criação dos scripts C# de controle de vídeo e holograma.

**Etapa 6:** Configuração do sistema XR, mesmo com a impossibilidade de teste de movimentação no macOS.

## SEÇÃO 9 - REFLEXÃO FINAL
**9.1 Aprendizado:** Consolidação do entendimento sobre hierarquias no Unity, gestão de pacotes e o mapeamento de eventos via XR Interaction Toolkit vinculados a códigos próprios.

**9.2 Dificuldades Previstas:** A limitação crítica de hardware (macOS) impossibilitou testes práticos de colisão, movimentação e emissão de Raycast, exigindo que o desenvolvimento interativo fosse estruturado puramente de forma teórica na interface do Editor.

**9.3 Melhorias Futuras:** Acessar hardware compatível para validar as mecânicas desenvolvidas e expandir a galeria integrando a lógica de Web3 aos quadros expostos.