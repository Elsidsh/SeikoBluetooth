#using UnityEngine;
using System.Collections.Generic;

public class GameManager : MonoBehaviour
{
    public static GameManager Instance;
    public BluetoothBridge btBridge;
    public List<Player> players = new List<Player>();
    public int currentPlayerIndex = 0;

    void Awake() {
        if (Instance == null) Instance = this;
        else Destroy(gameObject);
    }

    void Start() {
        // إعداد تجريبي: لاعبين: لاعب بشري وخصم AI
        players.Clear();
        players.Add(new Player(0, "You", PlayerType.Human));
        players.Add(new Player(1, "Bot", PlayerType.AI));
    }

    public void OnDiceRolled(int value) {
        Debug.Log($"[GameManager] Rolled {value} by player {currentPlayerIndex}");
        // أرسل الشبكة
        if (btBridge != null && btBridge.IsConnected()) {
            var msg = new NetworkMsg { type = "roll", player = currentPlayerIndex, value = value };
            string json = JsonUtility.ToJson(msg);
            btBridge.SendJson(json);
        }
        ResolveRoll(currentPlayerIndex, value);
    }

    void ResolveRoll(int playerIdx, int val) {
        // تبسيط: نحرك قطعة افتراضية ونتنقل للدور التالي
        Debug.Log($"[GameManager] Resolve roll for {playerIdx} val={val}");
        NextTurn();
    }

    void NextTurn() {
        currentPlayerIndex = (currentPlayerIndex + 1) % players.Count;
        if (players[currentPlayerIndex].type == PlayerType.AI) {
            AIPlayer.DoTurn(currentPlayerIndex);
        } else {
            Debug.Log($"[GameManager] Turn for human: {currentPlayerIndex}");
        }
    }

    // يستقبل رسائل بلوتوث من الجسر
    public void OnBluetoothMessage(string json) {
        Debug.Log("[GameManager] Received BT message: " + json);
        var msg = JsonUtility.FromJson<NetworkMsg>(json);
        if (msg.type == "roll") {
            // لو رسالة رمية من الخصم، طبقها محلياً
            if (msg.player != currentPlayerIndex) {
                ResolveRoll(msg.player, msg.value);
            }
        } else if (msg.type == "move") {
            // معالجة حركة أخرى
        }
    }
}

[System.Serializable]
public class NetworkMsg {
    public string type;
    public int player;
    public int value;
    public int pieceId;
    public int to;
} SeikoBluetooth
