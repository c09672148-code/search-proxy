Deno.serve(async (req) => {
  const url = new URL(req.url);
  const query = url.searchParams.get('q');
  if (!query) {
    return new Response(JSON.stringify({ error: "no query" }), {
      status: 400,
      headers: { "Content-Type": "application/json" }
    });
  }
  const EXA_API_KEY = "f5132bd2-a5ef-47ce-9111-14a98f7c7974";
  const res = await fetch("https://api.exa.ai/answer", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": EXA_API_KEY
    },
    body: JSON.stringify({ query: query, text: true })
  });
  const data = await res.text();
  return new Response(data, {
    status: res.status,
    headers: { "Content-Type": "application/json" }
  });
});
