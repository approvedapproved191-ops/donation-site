# donation-site<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Emergency Relief Fund</title>

  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js"></script>

  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f5f7fb;
      color: #111;
      text-align: center;
    }

    header {
      background: #0f172a;
      color: white;
      padding: 35px 20px;
    }

    header h1 {
      margin: 0;
      font-size: 28px;
    }

    header p {
      opacity: 0.8;
    }

    .btn {
      display: inline-block;
      margin-top: 12px;
      padding: 12px 18px;
      background: #ef4444;
      color: white;
      text-decoration: none;
      border-radius: 8px;
      font-weight: bold;
    }

    .container {
      max-width: 900px;
      margin: auto;
      padding: 20px;
    }

    .card {
      background: white;
      padding: 15px;
      margin: 10px 0;
      border-radius: 10px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.06);
      text-align: left;
    }

    .progress-box {
      background: white;
      padding: 20px;
      border-radius: 10px;
      margin: 20px 0;
      box-shadow: 0 2px 8px rgba(0,0,0,0.06);
    }

    .bar-bg {
      width: 100%;
      height: 16px;
      background: #e5e7eb;
      border-radius: 20px;
      overflow: hidden;
    }

    .bar {
      height: 16px;
      width: 0%;
      background: #22c55e;
      transition: 0.4s;
    }

    .alert {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: #111827;
      color: white;
      padding: 12px 15px;
      border-radius: 10px;
      display: none;
      font-size: 14px;
    }
  </style>
</head>

<body>

<header>
  <h1>Emergency Relief Fund</h1>
  <p>Support families in urgent need of humanitarian aid</p>

  <a class="btn" href="https://flutterwave.com/donate/weemuotktpvm" target="_blank">
    Donate Now
  </a>
</header>

<div class="container">

  <!-- PROGRESS -->
  <div class="progress-box">
    <h2>Live Progress</h2>

    <div class="bar-bg">
      <div class="bar" id="bar"></div>
    </div>

    <p id="progressText">Loading...</p>
  </div>

  <!-- DONORS -->
  <h2>Live Donor Wall ❤️</h2>
  <div id="donations"></div>

</div>

<div class="alert" id="alert"></div>

<script>
  // 🔴 PUT YOUR SUPABASE DETAILS HERE
  const supabaseUrl = "https://YOUR_PROJECT.supabase.co";
  const supabaseKey = "YOUR_ANON_KEY";

  const client = supabase.createClient(supabaseUrl, supabaseKey);

  let goal = 10000;
  let raised = 0;

  // LOAD CAMPAIGN DATA
  async function loadCampaign() {
    let { data } = await client
      .from("campaign")
      .select("*")
      .eq("id", 1)
      .single();

    if (data) {
      goal = data.goal;
      raised = data.raised;

      let percent = Math.min((raised / goal) * 100, 100);

      document.getElementById("bar").style.width = percent + "%";
      document.getElementById("progressText").innerText =
        `$${raised} raised of $${goal}`;
    }
  }

  // LOAD DONATIONS
  async function loadDonations() {
    let { data } = await client
      .from("donations")
      .select("*")
      .order("created_at", { ascending: false });

    document.getElementById("donations").innerHTML = (data || []).map(d => `
      <div class="card">
        <strong>${d.name || "Anonymous"}</strong><br/>
        💰 ${d.amount} ${d.currency || ""}<br/>
        <small>${d.message || ""}</small>
      </div>
    `).join("");
  }

  // ALERT POPUP
  function showAlert(text) {
    const el = document.getElementById("alert");
    el.innerText = text;
    el.style.display = "block";
    setTimeout(() => el.style.display = "none", 3000);
  }

  loadCampaign();
  loadDonations();

  // REAL-TIME UPDATES
  client.channel('donations')
    .on('postgres_changes',
      { event: '*', schema: 'public', table: 'donations' },
      () => {
        loadDonations();
        loadCampaign();
        showAlert("💖 New donation received!");
      }
    )
    .subscribe();
</script>

</body>
</html>