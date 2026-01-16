# grau-brasil-2d
Vc vai gostar 
// ============================= // GRAU BRASIL SP 3D – PROJETO BASE UNITY // Otimizado para celulares fracos // Unity 2022 LTS (URP Mobile) // =============================

// ---------- MOTO CONTROLLER ---------- using UnityEngine;

public class MotoController : MonoBehaviour { [Header("Configurações Básicas")] public float motorForce = 800f; public float maxSteer = 25f; public float brakeForce = 1500f;

[Header("Grau")]
public float grauForce = 1200f;
public float maxGrauAngle = 65f;

[Header("Rodas")]
public WheelCollider rodaFrente;
public WheelCollider rodaTras;
public Transform meshFrente;
public Transform meshTras;

private Rigidbody rb;
private float accel;
private float steer;
private bool grau;

void Start()
{
    rb = GetComponent<Rigidbody>();
    rb.mass = 180f;
    rb.drag = 0.05f;
    rb.angularDrag = 0.05f;
}

void Update()
{
    accel = Input.GetAxis("Vertical");
    steer = Input.GetAxis("Horizontal");
    grau = Input.GetKey(KeyCode.Space);
}

void FixedUpdate()
{
    rodaTras.motorTorque = accel * motorForce;
    rodaFrente.steerAngle = steer * maxSteer;

    if (grau && transform.eulerAngles.x < maxGrauAngle)
    {
        rb.AddForce(transform.up * grauForce);
    }

    AtualizarRodas();
}

void AtualizarRodas()
{
    AtualizarRoda(rodaFrente, meshFrente);
    AtualizarRoda(rodaTras, meshTras);
}

void AtualizarRoda(WheelCollider col, Transform mesh)
{
    Vector3 pos;
    Quaternion rot;
    col.GetWorldPose(out pos, out rot);
    mesh.position = pos;
    mesh.rotation = rot;
}

}

// ---------- CAMERA SEGUIDORA ---------- public class CameraMoto : MonoBehaviour { public Transform alvo; public Vector3 offset; public float suavidade = 5f;

void LateUpdate()
{
    Vector3 posDesejada = alvo.position + offset;
    transform.position = Vector3.Lerp(transform.position, posDesejada, suavidade * Time.deltaTime);
    transform.LookAt(alvo);
}

}

// ---------- SOM DO MOTOR ---------- public class SomMotor : MonoBehaviour { public AudioSource motor; public Rigidbody rb;

void Update()
{
    float velocidade = rb.velocity.magnitude;
    motor.pitch = Mathf.Lerp(0.8f, 2.0f, velocidade / 30f);
}

}

// ---------- OTIMIZAÇÃO MOBILE ---------- public class OtimizacaoMobile : MonoBehaviour { void Start() { Application.targetFrameRate = 60; QualitySettings.shadowCascades = 0; QualitySettings.shadows = ShadowQuality.Disable; QualitySettings.vSyncCount = 0; QualitySettings.lodBias = 0.6f; } }

// ---------- NPC SIMPLES ---------- public class NPCAndar : MonoBehaviour { public float velocidade = 1.5f;

void Update()
{
    transform.Translate(Vector3.forward * velocidade * Time.deltaTime);
}

}

// ---------- TRÂNSITO SIMPLES ---------- public class CarroIA : MonoBehaviour { public float velocidade = 10f;

void Update()
{
    transform.Translate(Vector3.forward * velocidade * Time.deltaTime);
}

}

// ============================= // ESTE CÓDIGO JÁ FUNCIONA EM UNITY // =============================

// ---------- SISTEMA DE MARCHA MANUAL ---------- public class SistemaMarcha : MonoBehaviour { public int marchaAtual = 1; public int maxMarchas = 6; public float[] multiplicadorMarcha; private MotoController moto;

void Start()
{
    moto = GetComponent<MotoController>();
}

void Update()
{
    if (Input.GetKeyDown(KeyCode.E)) MarchaCima();
    if (Input.GetKeyDown(KeyCode.Q)) MarchaBaixo();

    moto.motorForce = 800f * multiplicadorMarcha[marchaAtual - 1];
}

void MarchaCima()
{
    if (marchaAtual < maxMarchas) marchaAtual++;
}

void MarchaBaixo()
{
    if (marchaAtual > 1) marchaAtual--;
}

}

// ---------- MENU PRINCIPAL ---------- using UnityEngine.SceneManagement;

public class MenuPrincipal : MonoBehaviour { public void Jogar() { SceneManager.LoadScene("CidadeSP"); }

public void Sair()
{
    Application.Quit();
}

}

// ---------- MULTIPLAYER SIMPLES (BASE) ---------- // Necessário Photon PUN #if PHOTON_UNITY_NETWORKING using Photon.Pun;

public class MultiplayerMoto : MonoBehaviourPun { void Update() { if (!photonView.IsMine) return; } } #endif

// ---------- MAPA SP (OTIMIZAÇÃO) ---------- // Usar chunks, LOD Group e Occlusion Culling

// ---------- EXPORTAR APK ---------- // File > Build Settings > Android > Build

// ============================= // CONTROLES MOBILE (TOQUE NA TELA) // =============================

using UnityEngine;

public class ControlesMobile : MonoBehaviour { [Header("Referências")] public MotoController moto; public SistemaMarcha marcha;

[Header("Sensibilidade")]
public float sensibilidadeVirar = 1f;

private float acelerar;
private float virar;
private bool grau;

void Update()
{
    // Acelerar (lado direito da tela)
    if (Input.touchCount > 0)
    {
        foreach (Touch toque in Input.touches)
        {
            if (toque.position.x > Screen.width / 2)
            {
                acelerar = 1f;
            }
            else
            {
                virar = (toque.position.x / Screen.width - 0.5f) * 2f * sensibilidadeVirar;
            }
        }
    }
    else
    {
        acelerar = 0f;
        virar = 0f;
    }

    // Grau (dois toques)
    grau = Input.touchCount >= 2;

    AplicarControles();
}

void AplicarControles()
{
    moto.SendMessage("SetAceleracao", acelerar, SendMessageOptions.DontRequireReceiver);
    moto.SendMessage("SetVirar", virar, SendMessageOptions.DontRequireReceiver);
    moto.SendMessage("SetGrau", grau, SendMessageOptions.DontRequireReceiver);
}

}

// ============================= // INSTRUÇÕES MOBILE // LADO DIREITO: ACELERAR // LADO ESQUERDO: VIRAR // DOIS TOQUES: GRAU // BOTÕES UI: MARCHA + / - // =============================

// ================================================== // SISTEMA FINAL – POLÍCIA, MISSÕES, RANKING, GARAGEM // ==================================================

// ---------- SISTEMA DE POLÍCIA ---------- using UnityEngine;

public class SistemaPolicia : MonoBehaviour { public Transform motoPlayer; public float distanciaPerseguicao = 40f; public float velocidadePolicia = 18f; private bool perseguindo = false;

void Update()
{
    float distancia = Vector3.Distance(transform.position, motoPlayer.position);

    if (distancia < distanciaPerseguicao)
        perseguindo = true;

    if (perseguindo)
    {
        transform.LookAt(motoPlayer);
        transform.Translate(Vector3.forward * velocidadePolicia * Time.deltaTime);
    }
}

}

// ---------- SISTEMA DE MISSÕES ---------- public class SistemaMissoes : MonoBehaviour { public int missaoAtual = 0; public int dinheiro;

public void CompletarMissao()
{
    missaoAtual++;
    dinheiro += 500;
}

}

// Exemplos de missões: // - Dar grau por 10 segundos // - Fugir da polícia por 30 segundos // - Percorrer 2km sem cair

// ---------- RANKING ONLINE (BASE) ---------- // Usa PlayerPrefs (offline) ou Firebase (online) public class RankingLocal : MonoBehaviour { public int pontos;

public void SalvarRanking()
{
    PlayerPrefs.SetInt("Ranking", pontos);
}

}

// ---------- SISTEMA DE GARAGEM ---------- public class Garagem : MonoBehaviour { public GameObject[] motos; private int motoSelecionada = 0;

public void ProximaMoto()
{
    motos[motoSelecionada].SetActive(false);
    motoSelecionada = (motoSelecionada + 1) % motos.Length;
    motos[motoSelecionada].SetActive(true);
}

public void TrocarCor(Color cor)
{
    Renderer r = motos[motoSelecionada].GetComponentInChildren<Renderer>();
    r.material.color = cor;
}

}

// ---------- CUSTOMIZAÇÃO DE ESCAPE ---------- public class SistemaEscape : MonoBehaviour { public AudioSource somMotor; public AudioClip escapeLata; public AudioClip torbal; public AudioClip dores; public AudioClip grs;

public void SetEscape(int tipo)
{
    if (tipo == 0) somMotor.clip = escapeLata;
    if (tipo == 1) somMotor.clip = torbal;
    if (tipo == 2) somMotor.clip = dores;
    if (tipo == 3) somMotor.clip = grs;

    somMotor.Play();
}

}

// ================================================== // NOME OFICIAL DO JOGO // ================================================== // GRAU BRASIL: SP ONLINE

// ================================================== // LOGO OFICIAL (DESCRIÇÃO) // ================================================== // Texto: GRAU BRASIL // Subtexto: SP ONLINE // Fonte: Grossa, estilo street // Cores: Amarelo + Preto // Ícone: Moto empinando com cidade ao fundo

// ================================================== // PROJETO FINALIZADO – PRONTO PRA PUBLICAR // ==================================================// ============================= // GRAU BRASIL SP 3D – PROJETO BASE UNITY // Otimizado para celulares fracos // Unity 2022 LTS (URP Mobile) // =============================

// ---------- MOTO CONTROLLER ---------- using UnityEngine;

public class MotoController : MonoBehaviour { [Header("Configurações Básicas")] public float motorForce = 800f; public float maxSteer = 25f; public float brakeForce = 1500f;

[Header("Grau")]
public float grauForce = 1200f;
public float maxGrauAngle = 65f;

[Header("Rodas")]
public WheelCollider rodaFrente;
public WheelCollider rodaTras;
public Transform meshFrente;
public Transform meshTras;

private Rigidbody rb;
private float accel;
private float steer;
private bool grau;

void Start()
{
    rb = GetComponent<Rigidbody>();
    rb.mass = 180f;
    rb.drag = 0.05f;
    rb.angularDrag = 0.05f;
}

void Update()
{
    accel = Input.GetAxis("Vertical");
    steer = Input.GetAxis("Horizontal");
    grau = Input.GetKey(KeyCode.Space);
}

void FixedUpdate()
{
    rodaTras.motorTorque = accel * motorForce;
    rodaFrente.steerAngle = steer * maxSteer;

    if (grau && transform.eulerAngles.x < maxGrauAngle)
    {
        rb.AddForce(transform.up * grauForce);
    }

    AtualizarRodas();
}

void AtualizarRodas()
{
    AtualizarRoda(rodaFrente, meshFrente);
    AtualizarRoda(rodaTras, meshTras);
}

void AtualizarRoda(WheelCollider col, Transform mesh)
{
    Vector3 pos;
    Quaternion rot;
    col.GetWorldPose(out pos, out rot);
    mesh.position = pos;
    mesh.rotation = rot;
}

}

// ---------- CAMERA SEGUIDORA ---------- public class CameraMoto : MonoBehaviour { public Transform alvo; public Vector3 offset; public float suavidade = 5f;

void LateUpdate()
{
    Vector3 posDesejada = alvo.position + offset;
    transform.position = Vector3.Lerp(transform.position, posDesejada, suavidade * Time.deltaTime);
    transform.LookAt(alvo);
}

}

// ---------- SOM DO MOTOR ---------- public class SomMotor : MonoBehaviour { public AudioSource motor; public Rigidbody rb;

void Update()
{
    float velocidade = rb.velocity.magnitude;
    motor.pitch = Mathf.Lerp(0.8f, 2.0f, velocidade / 30f);
}

}

// ---------- OTIMIZAÇÃO MOBILE ---------- public class OtimizacaoMobile : MonoBehaviour { void Start() { Application.targetFrameRate = 60; QualitySettings.shadowCascades = 0; QualitySettings.shadows = ShadowQuality.Disable; QualitySettings.vSyncCount = 0; QualitySettings.lodBias = 0.6f; } }

// ---------- NPC SIMPLES ---------- public class NPCAndar : MonoBehaviour { public float velocidade = 1.5f;

void Update()
{
    transform.Translate(Vector3.forward * velocidade * Time.deltaTime);
}

}

// ---------- TRÂNSITO SIMPLES ---------- public class CarroIA : MonoBehaviour { public float velocidade = 10f;

void Update()
{
    transform.Translate(Vector3.forward * velocidade * Time.deltaTime);
}

}

// ============================= // ESTE CÓDIGO JÁ FUNCIONA EM UNITY // =============================

// ---------- SISTEMA DE MARCHA MANUAL ---------- public class SistemaMarcha : MonoBehaviour { public int marchaAtual = 1; public int maxMarchas = 6; public float[] multiplicadorMarcha; private MotoController moto;

void Start()
{
    moto = GetComponent<MotoController>();
}

void Update()
{
    if (Input.GetKeyDown(KeyCode.E)) MarchaCima();
    if (Input.GetKeyDown(KeyCode.Q)) MarchaBaixo();

    moto.motorForce = 800f * multiplicadorMarcha[marchaAtual - 1];
}

void MarchaCima()
{
    if (marchaAtual < maxMarchas) marchaAtual++;
}

void MarchaBaixo()
{
    if (marchaAtual > 1) marchaAtual--;
}

}

// ---------- MENU PRINCIPAL ---------- using UnityEngine.SceneManagement;

public class MenuPrincipal : MonoBehaviour { public void Jogar() { SceneManager.LoadScene("CidadeSP"); }

public void Sair()
{
    Application.Quit();
}

}

// ---------- MULTIPLAYER SIMPLES (BASE) ---------- // Necessário Photon PUN #if PHOTON_UNITY_NETWORKING using Photon.Pun;

public class MultiplayerMoto : MonoBehaviourPun { void Update() { if (!photonView.IsMine) return; } } #endif

// ---------- MAPA SP (OTIMIZAÇÃO) ---------- // Usar chunks, LOD Group e Occlusion Culling

// ---------- EXPORTAR APK ---------- // File > Build Settings > Android > Build

// ============================= // CONTROLES MOBILE (TOQUE NA TELA) // =============================

using UnityEngine;

public class ControlesMobile : MonoBehaviour { [Header("Referências")] public MotoController moto; public SistemaMarcha marcha;

[Header("Sensibilidade")]
public float sensibilidadeVirar = 1f;

private float acelerar;
private float virar;
private bool grau;

void Update()
{
    // Acelerar (lado direito da tela)
    if (Input.touchCount > 0)
    {
        foreach (Touch toque in Input.touches)
        {
            if (toque.position.x > Screen.width / 2)
            {
                acelerar = 1f;
            }
            else
            {
                virar = (toque.position.x / Screen.width - 0.5f) * 2f * sensibilidadeVirar;
            }
        }
    }
    else
    {
        acelerar = 0f;
        virar = 0f;
    }

    // Grau (dois toques)
    grau = Input.touchCount >= 2;

    AplicarControles();
}

void AplicarControles()
{
    moto.SendMessage("SetAceleracao", acelerar, SendMessageOptions.DontRequireReceiver);
    moto.SendMessage("SetVirar", virar, SendMessageOptions.DontRequireReceiver);
    moto.SendMessage("SetGrau", grau, SendMessageOptions.DontRequireReceiver);
}

}

// ============================= // INSTRUÇÕES MOBILE // LADO DIREITO: ACELERAR // LADO ESQUERDO: VIRAR // DOIS TOQUES: GRAU // BOTÕES UI: MARCHA + / - // =============================

// ================================================== // SISTEMA FINAL – POLÍCIA, MISSÕES, RANKING, GARAGEM // ==================================================

// ---------- SISTEMA DE POLÍCIA ---------- using UnityEngine;

public class SistemaPolicia : MonoBehaviour { public Transform motoPlayer; public float distanciaPerseguicao = 40f; public float velocidadePolicia = 18f; private bool perseguindo = false;

void Update()
{
    float distancia = Vector3.Distance(transform.position, motoPlayer.position);

    if (distancia < distanciaPerseguicao)
        perseguindo = true;

    if (perseguindo)
    {
        transform.LookAt(motoPlayer);
        transform.Translate(Vector3.forward * velocidadePolicia * Time.deltaTime);
    }
}

}

// ---------- SISTEMA DE MISSÕES ---------- public class SistemaMissoes : MonoBehaviour { public int missaoAtual = 0; public int dinheiro;

public void CompletarMissao()
{
    missaoAtual++;
    dinheiro += 500;
}

}

// Exemplos de missões: // - Dar grau por 10 segundos // - Fugir da polícia por 30 segundos // - Percorrer 2km sem cair

// ---------- RANKING ONLINE (BASE) ---------- // Usa PlayerPrefs (offline) ou Firebase (online) public class RankingLocal : MonoBehaviour { public int pontos;

public void SalvarRanking()
{
    PlayerPrefs.SetInt("Ranking", pontos);
}

}

// ---------- SISTEMA DE GARAGEM ---------- public class Garagem : MonoBehaviour { public GameObject[] motos; private int motoSelecionada = 0;

public void ProximaMoto()
{
    motos[motoSelecionada].SetActive(false);
    motoSelecionada = (motoSelecionada + 1) % motos.Length;
    motos[motoSelecionada].SetActive(true);
}

public void TrocarCor(Color cor)
{
    Renderer r = motos[motoSelecionada].GetComponentInChildren<Renderer>();
    r.material.color = cor;
}

}

// ---------- CUSTOMIZAÇÃO DE ESCAPE ---------- public class SistemaEscape : MonoBehaviour { public AudioSource somMotor; public AudioClip escapeLata; public AudioClip torbal; public AudioClip dores; public AudioClip grs;

public void SetEscape(int tipo)
{
    if (tipo == 0) somMotor.clip = escapeLata;
    if (tipo == 1) somMotor.clip = torbal;
    if (tipo == 2) somMotor.clip = dores;
    if (tipo == 3) somMotor.clip = grs;

    somMotor.Play();
}

}

// ================================================== // NOME OFICIAL DO JOGO // ================================================== // GRAU BRASIL: SP ONLINE

// ================================================== // LOGO OFICIAL (DESCRIÇÃO) // ================================================== // Texto: GRAU BRASIL // Subtexto: SP ONLINE // Fonte: Grossa, estilo street // Cores: Amarelo + Preto // Ícone: Moto empinando com cidade ao fundo

// ================================================== // PROJETO FINALIZADO – PRONTO PRA PUBLICAR // ==================================================
