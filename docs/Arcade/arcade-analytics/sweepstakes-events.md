---
title: Sweepstakes Events
deprecated: false
hidden: false
metadata:
  robots: index
---
Below is a list of analytics events triggered in Sweepstakes, along with their details.

> 📘 Good to know
>
> These are examples of the front-end events currently captured in Sweepstakes. Some events are only sent when the related feature is turned on for your game (for example sharing, leaderboards, sponsors or groups), so not every event will appear in every setup. To confirm the exact list of events for your integration, please reach out to your LiveLike team.

### **Event List**

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th style={{ textAlign: "left" }}>
        **Event Name**
      </th>
      <th style={{ textAlign: "left" }}>
        **Event Trigger Condition**
      </th>
      <th style={{ textAlign: "left" }}>
        **Event Properties**

        _(not included default event properties as outlined [here](https://docs.livelike.com/docs/arcade-analytics) )_
      </th>
      <th style={{ textAlign: "left" }}>
        **Event Description**
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td style={{ textAlign: "left" }}>
        **session\_start**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user starts a web session.
      </td>
      <td style={{ textAlign: "left" }}>
        —
      </td>
      <td style={{ textAlign: "left" }}>
        Marks the beginning of a session.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **session\_stop**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user exits the web session.
      </td>
      <td style={{ textAlign: "left" }}>
        `duration` (in seconds)
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks the total session length.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **view\_sweepstake**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user views the sweepstake details or landing screen.
      </td>
      <td style={{ textAlign: "left" }}>
        —
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks views of the sweepstake details or landing screen.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **click\_join\_sweepstake**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user clicks the Join / Participate button on any screen.
      </td>
      <td style={{ textAlign: "left" }}>
        `source` (home, popup, banner)
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks the start of participation.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **extra\_entry\_earned**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user earns an extra entry after a qualifying action (e.g. email submission, referral). Only sent if extra entries are enabled.
      </td>
      <td style={{ textAlign: "left" }}>
        `source` (free, reward\_points, quest, mini\_games, custom\_action)
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks extra entries earned.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **view\_sweepstake\_result**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user views the result or winner announcement screen.
      </td>
      <td style={{ textAlign: "left" }}>
        —
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks result views.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **game\_completed**
      </td>
      <td style={{ textAlign: "left" }}>
        After the user successfully enters the sweepstake.
      </td>
      <td style={{ textAlign: "left" }}>
        —
      </td>
      <td style={{ textAlign: "left" }}>
        Captures successful participation.
      </td>
    </tr>
  </tbody>
</Table>