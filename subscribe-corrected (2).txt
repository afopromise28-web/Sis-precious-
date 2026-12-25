// Vercel serverless function: POST /api/subscribe
// 1) Saves the person to your Brevo contact list (this is your collated email list)
// 2) Sends them an automatic welcome email, with your WhatsApp number inside
//
// Environment variables to set in Vercel (Project > Settings > Environment Variables):
//   BREVO_API_KEY   (required)  your Brevo API key
//   SENDER_EMAIL    (required)  a sender email you verified in Brevo
//   BREVO_LIST_ID   (required)  the number id of your Brevo contact list
//   SENDER_NAME     (optional)  defaults to "Bukunmi Afolabi"
//   WHATSAPP        (optional)  defaults to 2347010319584
//   CALENDLY_URL    (optional)  defaults to https://calendly.com/bukunmiiafolabi/30min
//   NOTIFY_EMAIL    (optional)  where new-lead alerts go; defaults to SENDER_EMAIL

const esc = (s) =>
  String(s).replace(/[&<>"']/g, (c) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));

module.exports = async (req, res) => {
  if (req.method !== 'POST') {
    res.setHeader('Allow', 'POST');
    return res.status(405).json({ ok: false });
  }

  const body = typeof req.body === 'string' ? safeJson(req.body) : req.body || {};
  const name = String(body.name || '').trim().slice(0, 80);
  const email = String(body.email || '').trim().toLowerCase().slice(0, 120);
  const details = String(body.details || '').trim().slice(0, 1000);

  // Honeypot: bots fill this hidden field. Pretend success, do nothing.
  if (body.website) return res.status(200).json({ ok: true });

  if (!name || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    return res.status(400).json({ ok: false, error: 'invalid' });
  }

  const { BREVO_API_KEY, SENDER_EMAIL, BREVO_LIST_ID } = process.env;
  if (!BREVO_API_KEY || !SENDER_EMAIL || !BREVO_LIST_ID) {
    console.error('Missing env vars');
    return res.status(500).json({ ok: false, error: 'config' });
  }

  const senderName = process.env.SENDER_NAME || 'Bukunmi Afolabi';
  const whatsapp = (process.env.WHATSAPP || '2347010319584').replace(/\D/g, '');
  const calendly = process.env.CALENDLY_URL || 'https://calendly.com/bukunmiiafolabi/30min';
  const notifyTo = process.env.NOTIFY_EMAIL || SENDER_EMAIL;
  const headers = { 'api-key': BREVO_API_KEY, 'content-type': 'application/json', accept: 'application/json' };
  const firstName = name.split(' ')[0];

  try {
    // 1) Save contact to list (updateEnabled = no error if they sign up twice)
    const c = await fetch('https://api.brevo.com/v3/contacts', {
      method: 'POST',
      headers,
      body: JSON.stringify({
        email,
        attributes: { FIRSTNAME: name },
        listIds: [Number(BREVO_LIST_ID)],
        updateEnabled: true,
      }),
    });
    if (!c.ok && c.status !== 204) {
      console.error('Brevo contact error', c.status, await c.text());
      return res.status(502).json({ ok: false });
    }

    // 2) Welcome email
    const html = `
<div style="background:#FDFBFC;padding:24px 12px;font-family:Arial,Helvetica,sans-serif;">
  <div style="max-width:520px;margin:0 auto;background:#ffffff;border:1px solid #E8A8D8;border-radius:16px;overflow:hidden;">
    <div style="background:#3A0C46;padding:28px 24px;text-align:center;">
      <div style="color:#F6B619;font-size:12px;letter-spacing:2px;font-weight:bold;">WELCOME</div>
      <div style="color:#FDFBFC;font-size:22px;font-weight:bold;margin-top:8px;line-height:1.3;">Your vision deserves a launch date.</div>
    </div>
    <div style="padding:28px 24px;text-align:center;color:#160A18;font-size:14px;line-height:1.7;">
      <p style="margin:0 0 14px;">Hi ${esc(firstName)},</p>
      <p style="margin:0 0 14px;">Thank you for joining the interest list. I help busy founders plan, coordinate their team, and launch their vision in 30 days.</p>
      <p style="margin:0 0 14px;">Have a question, or want to tell me what you are building? Reach me directly on WhatsApp:</p>
      <p style="margin:18px 0;">
        <a href="https://wa.me/${whatsapp}" style="background:#B81D93;color:#ffffff;text-decoration:none;padding:13px 24px;border-radius:999px;font-weight:bold;display:inline-block;">Chat on WhatsApp</a>
      </p>
      <p style="margin:0 0 14px;color:#4a3a4d;">+${whatsapp.replace(/(\d{3})(\d{3})(\d{3})(\d{4})/, '$1 $2 $3 $4')}</p>
      ${calendly ? `<p style="margin:0 0 14px;">Prefer a call? <a href="${esc(calendly)}" style="color:#B81D93;font-weight:bold;">Book a free 20-min call</a>.</p>` : ''}
      <p style="margin:18px 0 0;font-size:13px;">
        <a href="https://www.instagram.com/_bukunmiafolabi?gwpx=bWh2ZWk0NHQxZXZ0" style="color:#B81D93;text-decoration:none;font-weight:bold;">Instagram</a>
        &nbsp;·&nbsp;
        <a href="https://www.linkedin.com/in/bukunmi-afolabi-323aaa244?utm_source=share_via&amp;utm_content=profile&amp;utm_medium=member_android" style="color:#B81D93;text-decoration:none;font-weight:bold;">LinkedIn</a>
      </p>
      <p style="margin:22px 0 0;">Talk soon,<br><strong>${esc(senderName)}</strong><br><span style="color:#4a3a4d;">Project Coordinator</span></p>
    </div>
  </div>
</div>`;

    const m = await fetch('https://api.brevo.com/v3/smtp/email', {
      method: 'POST',
      headers,
      body: JSON.stringify({
        sender: { name: senderName, email: SENDER_EMAIL },
        to: [{ email, name }],
        // Send you a blind copy of the exact welcome email.
        bcc: [{ email: notifyTo }],
        subject: `Welcome, ${firstName}. Let's launch your vision`,
        htmlContent: html,
      }),
    });
    if (!m.ok) {
      console.error('Brevo email error', m.status, await m.text());
      return res.status(502).json({ ok: false });
    }

    // 3) Lead alert to you, with their project details (never blocks the visitor)
    try {
      const alertHtml = `
<div style="font-family:Arial,Helvetica,sans-serif;font-size:14px;line-height:1.6;color:#160A18;">
  <p><strong>New interest list sign-up</strong></p>
  <p>Name: ${esc(name)}<br>Email: ${esc(email)}</p>
  <p><strong>Brief project details:</strong><br>${details ? esc(details).replace(/\n/g, '<br>') : '<em>(not provided)</em>'}</p>
</div>`;
      const a = await fetch('https://api.brevo.com/v3/smtp/email', {
        method: 'POST',
        headers,
        body: JSON.stringify({
          sender: { name: 'Landing Page', email: SENDER_EMAIL },
          to: [{ email: notifyTo }],
          replyTo: { email, name },
          subject: `New lead: ${name}`,
          htmlContent: alertHtml,
        }),
      });
      if (!a.ok) console.error('Brevo alert error', a.status, await a.text());
    } catch (e) {
      console.error('Alert failed', e);
    }

    return res.status(200).json({ ok: true });
  } catch (err) {
    console.error(err);
    return res.status(500).json({ ok: false });
  }
};

function safeJson(s) {
  try { return JSON.parse(s); } catch { return {}; }
}
