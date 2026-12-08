const express = require("express");
const OpenAI = require("openai");

const app = express();
app.use(express.json({ limit: "1mb" }));

const ALLOWED_ORIGIN =
  "https://pourlesapplications6-lang.github.io";

app.use((req, res, next) => {
  const origin = req.headers.origin;

  if (origin === ALLOWED_ORIGIN) {
    res.setHeader("Access-Control-Allow-Origin", origin);
  }

  res.setHeader(
    "Access-Control-Allow-Methods",
    "GET, POST, OPTIONS"
  );
  res.setHeader(
    "Access-Control-Allow-Headers",
    "Content-Type"
  );

  if (req.method === "OPTIONS") {
    return res.sendStatus(204);
  }

  next();
});

app.get("/health", (req, res) => {
  res.json({
    status: "ok",
    app: "FIRMIN LE VISIONNAIRE X"
  });
});

app.post("/analyze", async (req, res) => {
  try {
    const { homeTeam, awayTeam, matchContext } = req.body;

    if (!homeTeam || !awayTeam) {
      return res.status(400).json({
        error: "Les deux équipes sont obligatoires."
      });
    }

    if (!process.env.OPENAI_API_KEY) {
      return res.status(503).json({
        error: "La clé API OpenAI n'est pas configurée."
      });
    }

    const openai = new OpenAI({
      apiKey: process.env.OPENAI_API_KEY
    });

    const response = await openai.responses.create({
      model: "gpt-4.1-mini",
      instructions:
        "Tu es FIRMIN LE VISIONNAIRE X, spécialiste de l'analyse du football. Réponds en français. Sois prudent. N'invente pas de statistiques, de blessures ou de compositions. Donne des probabilités estimatives, un score possible et des buteurs uniquement si les informations le permettent. Rappelle que les pronostics ne sont jamais garantis.",
      input:
        "Analyse ce match : " +
        homeTeam + " contre " + awayTeam +
        ". Informations supplémentaires : " +
        (matchContext || "Aucune information supplémentaire.")
    });

    res.json({
      success: true,
      analysis: response.output_text
    });

  } catch (error) {
    console.error("Erreur analyse :", error);

    res.status(500).json({
      error: error.message || "Erreur inconnue",
      status: error.status || 500
    });
  }
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, "0.0.0.0", () => {
  console.log(
    "FIRMIN LE VISIONNAIRE X démarre sur le port " + PORT
  );
});
