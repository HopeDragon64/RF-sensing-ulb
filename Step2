% Step 2
% - Envoi simultané de cosinus définis sur la grille de fréquence

Fs = 48000;
Q = 1024; % nombre de fréquence dans la grille / 2
Tp = Q/Fs;
n = Q;

t = (0:n-1)/Fs;
x = zeros(1,n);

for i = 0:Q/2-1
    f = i*Fs/Q;
    x = x + cos(2*pi*f.*t + 2*pi*rand);
end

figure(Name="Temporel");
plot(t,x);
