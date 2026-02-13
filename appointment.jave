package com.example.project.entities;

import javax.persistence.*;
import java.time.LocalDateTime;

@Entity
public class Appointment {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne
    private Client client;

    @ManyToOne
    private Advisor advisor;

    @Column(nullable = false)
    private LocalDateTime date;

    public Appointment() {}

    public Appointment(Long id, Client client, Advisor advisor, LocalDateTime date) {
        this.id = id;
        this.client = client;
        this.advisor = advisor;
        this.date = date;
    }

    public Long getId() { return id; }
    public Client getClient() { return client; }
    public void setClient(Client client) { this.client = client; }
    public Advisor getAdvisor() { return advisor; }
    public void setAdvisor(Advisor advisor) { this.advisor = advisor; }
    public LocalDateTime getDate() { return date; }
    public void setDate(LocalDateTime date) { this.date = date; }
}
