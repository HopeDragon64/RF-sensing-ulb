Fs = 48000;
Q = 4096;
k = 1:Q/2-1; % À partir de 1, car 0< pareil mais en négatif
fk = k*Fs/Q;
T = Q/Fs;
t = (0:Q-1)'/Fs;

seqb = sign(randn(1,numel(k)));

x = zeros(Q,1);
x(k+1) = (Q/2) * seqb;
x(Q-k+1) = (Q/2) * seqb;
x_seq = real(ifft(x));
x_norm = x_seq/max(abs(x_seq));
figure(Name="Avec séquence binaire");
plot(t,x_norm)
xlabel('t(s)'); ylabel('Amplitude du signal envoyé avec séquence binaire');



y = zeros(Q,1);
y(k+1) = Q/2;   % indexation à partir de 1 sur Matlab
y(Q-k+1) = Q/2; % Gère les fréquences négatives : vu que ifft périodique de période Q => -k = Q-k --> Q-k+1 (indexation)
y_seq = real(ifft(y));
y_norm = y_seq/max(abs(y_seq));
figure(Name="Sans séquence binaire");
plot(t,y_norm)
xlabel('t()]'); ylabel('Amplitude du signal envoyé sans séquence binaire');


nbr_rep = 20;   % Même principe que Step1
x_rep = repmat(x_norm', 1, nbr_rep);

Transmitter = audioplayer(x_rep, Fs);
Receiver = audiorecorder(Fs, 16, 1);

play(Transmitter);
record(Receiver);

pause(nbr_rep*T+0.3); % On laisse tourner un peu plus longtemps pour voir la fin du signal envoyé
stop(Receiver);
stop(Transmitter);
x_rec = getaudiodata(Receiver);

trec = (0:length(x_rec)-1)/Fs;
figure(Name="Enregistrement du signal envoyé avec séquence binaire")
plot(trec,x_rec)
xlabel('t(s)'); ylabel('Amplitude du signal reçu');


id = 0.5*Fs;    
y_rec = x_rec(id+1:id+Q);   % On prend une période stable Q du signal reçu

Y_rec = fft(y_rec);

X = fft(x_norm);
H = zeros(Q,1);
H(k+1) = Y_rec(k+1) ./ X(k+1); % Partie pour f > 0
H(Q-k+1) = conj(H(k+1)); % Partie pour f < 0

h = ifft(H);
figure(Name="Réponse impulsionnelle")
plot(1000*t, real(h))
xlim([60 85]); xlabel('t(ms)'); ylabel('h estimée');
