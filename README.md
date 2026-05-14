Replit demo code: 
import { useState } from "react";

const emotionalReplies = { sad: [ "Mình cảm nhận được sự nặng nề trong lời nói của bạn.", "Có vẻ hôm nay không dễ dàng với bạn.", "EMA phát hiện tín hiệu cảm xúc buồn đang tăng.", "Bạn có muốn chia sẻ thêm cảm xúc của mình không?" ],

happy: [ "Nguồn năng lượng tích cực này rất rõ ràng.", "Khoảnh khắc này có vẻ thật ý nghĩa với bạn.", "EMA phát hiện cảm xúc tích cực mạnh.", "Mình cảm nhận được sự hào hứng trong lời nói của bạn." ],

neutral: [ "EMA đang tiếp tục phân tích chiều sâu cảm xúc.", "Tín hiệu cảm xúc hiện vẫn ổn định.", "Mình đang quan sát ngữ cảnh cuộc trò chuyện.", "Ký ức cảm xúc đang được đồng bộ hóa." ] };

export default function DeepSeekEMADemo() { const [userInput, setUserInput] = useState(""); const [messages, setMessages] = useState([ { type: "ai", text: "EMA system initialized. Emotional synchronization active." } ]);

const [memoryVault, setMemoryVault] = useState([]); const [memoryDetected, setMemoryDetected] = useState(false); const [memoryArchived, setMemoryArchived] = useState(false);

const analyzeEmotion = (text) => { const lower = text.toLowerCase();

if (
  lower.includes("buồn") ||
  lower.includes("mệt") ||
  lower.includes("cô đơn") ||
  lower.includes("tệ")
) {
  return {
    mood: "sad",
    score: 0.91
  };
}

if (
  lower.includes("vui") ||
  lower.includes("hạnh phúc") ||
  lower.includes("robot") ||
  lower.includes("inspired") ||
  lower.includes("tuyệt")
) {
  return {
    mood: "happy",
    score: 0.95
  };
}

return {
  mood: "neutral",
  score: 0.62
};

};

const generateReply = (mood) => { const replies = emotionalReplies[mood];

return replies[
  Math.floor(Math.random() * replies.length)
];

};

const retrieveMemory = (text) => { const lower = text.toLowerCase();

const roboticsMemory = memoryVault.find((memory) =>
  memory.text.toLowerCase().includes("robot")
);

if (
  roboticsMemory &&
  (lower.includes("robot") || lower.includes("robotics"))
) {
  return `Lần trước bạn từng nói: “${roboticsMemory.text}”`;
}

return null;

};

const handleSend = () => { if (!userInput.trim()) return;

const analysis = analyzeEmotion(userInput);

const recall = retrieveMemory(userInput);

const aiReply = recall || generateReply(analysis.mood);

const newMessages = [
  ...messages,
  {
    type: "user",
    text: userInput
  }
];

setMessages(newMessages);

setMemoryDetected(true);
setMemoryArchived(false);

setTimeout(() => {
  if (analysis.score > 0.8) {
    setMemoryVault((prev) => [
      ...prev,
      {
        id: prev.length + 1,
        text: userInput,
        mood: analysis.mood,
        score: analysis.score
      }
    ]);

    setMemoryArchived(true);
  }

  setMessages((prev) => [
    ...prev,
    {
      type: "ai",
      text: aiReply
    }
  ]);
}, 1200);

setUserInput("");

};

return ( <div className="min-h-screen bg-black text-white p-6 font-sans"> <div className="max-w-6xl mx-auto">

{/* HEADER */}
    <div className="text-center mb-10">
      <h1 className="text-5xl font-bold tracking-tight mb-4 text-cyan-300">
        🌌 DeepSeek-EMA
      </h1>

      <p className="text-gray-400 text-lg">
        Emotional Memory Architecture Prototype
      </p>
    </div>

    <div className="grid md:grid-cols-2 gap-6">

      {/* CHAT PANEL */}
      <div className="bg-zinc-900 border border-cyan-500/20 rounded-3xl p-6 shadow-2xl shadow-cyan-500/10">

        <div className="flex items-center justify-between mb-6">
          <h2 className="text-2xl font-semibold">
            Trò chuyện trực tiếp
          </h2>

          <div className="bg-cyan-500/20 text-cyan-300 px-4 py-1 rounded-full text-sm">
            EMA HOẠT ĐỘNG
          </div>
        </div>

        <div className="space-y-4 h-[500px] overflow-y-auto pr-2">

          {messages.map((msg, index) => (
            <div
              key={index}
              className={`p-4 rounded-2xl max-w-[85%] ${
                msg.type === "user"
                  ? "bg-zinc-800 ml-auto"
                  : "bg-zinc-800 border border-cyan-500/10"
              }`}
            >
              <p className="text-gray-100">
                {msg.text}
              </p>
            </div>
          ))}

          {memoryDetected && (
            <div className="bg-cyan-500/10 border border-cyan-400/20 p-4 rounded-2xl relative overflow-hidden animate-pulse">

              <div className="absolute inset-0 bg-cyan-400/10"></div>

              <div className="relative z-10">
                <div className="flex items-center gap-2 mb-2">
                  <div className="w-2 h-2 rounded-full bg-cyan-300 animate-ping"></div>

                  <span className="text-cyan-300 font-medium">
                    Ký ức cảm xúc được phát hiện
                  </span>
                </div>

                <p className="text-gray-300 text-sm">
                  Phân tích cảm xúc hoàn tất.
                </p>
              </div>
            </div>
          )}

          {memoryArchived && (
            <div className="bg-green-500/10 border border-green-400/20 p-4 rounded-2xl text-green-300 animate-pulse">
              ✓ Ký ức đã được lưu vào Emotional Vault.
            </div>
          )}
        </div>

        {/* INPUT */}
        <div className="mt-6 flex gap-3">
          <input
            value={userInput}
            onChange={(e) => setUserInput(e.target.value)}
            placeholder="Hãy viết điều gì đó giàu cảm xúc..."
            className="flex-1 bg-zinc-800 border border-zinc-700 rounded-2xl px-4 py-3 outline-none focus:border-cyan-500"
          />

          <button
            onClick={handleSend}
            className="bg-cyan-500/20 border border-cyan-500/30 px-6 rounded-2xl hover:bg-cyan-500/30 transition"
          >
            Gửi
          </button>
        </div>
      </div>

      {/* MEMORY VAULT */}
      <div className="bg-zinc-900 border border-blue-500/20 rounded-3xl p-6 shadow-2xl shadow-blue-500/10">

        <h2 className="text-2xl font-semibold mb-6">
          Kho ký ức cảm xúc
        </h2>

        <div className="space-y-4 max-h-[600px] overflow-y-auto pr-2">

          {memoryVault.length === 0 && (
            <div className="bg-zinc-800 p-4 rounded-2xl text-gray-400 text-sm">
              Chưa có ký ức nào được lưu.
            </div>
          )}

          {memoryVault.map((memory) => (
            <div
              key={memory.id}
              className="bg-gradient-to-r from-cyan-500/10 to-blue-500/10 border border-cyan-500/20 rounded-2xl p-4"
            >
              <div className="flex justify-between items-center mb-2">
                <span className="text-cyan-300 font-medium">
                  Memory Cluster #{memory.id}
                </span>

                <span className="text-xs text-gray-400 uppercase">
                  {memory.mood}
                </span>
              </div>

              <p className="text-gray-200 text-sm mb-3">
                {memory.text}
              </p>

              <div className="w-full h-2 bg-zinc-800 rounded-full overflow-hidden">
                <div
                  className="h-full bg-cyan-400"
                  style={{
                    width: `${memory.score * 100}%`
                  }}
                ></div>
              </div>
            </div>
          ))}
        </div>
      </div>
    </div>
  </div>
</div>

); }
